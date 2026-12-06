# Infraestrutura

O Terraform da aplicação e da VPC/EKS fica em `infra/terraform`. Os stacks PostgreSQL local e AWS, incluindo a pipeline de banco, ficam no repositório `POSTECH-DB`.

## Ambiente local: Kind e PostgreSQL

Para a fase 2, `infra/terraform/environments/local-kind` cria um cluster Kind chamado `postech-iac`; `POSTECH-DB/infra/terraform/environments/local-postgres` conecta a esse kubeconfig e cria o PostgreSQL, seu PVC, Service, namespace e Secrets. O metrics-server é instalado pelo Helm para que o HPA da API receba métricas de CPU. Nenhuma credencial AWS é necessária. O cluster `postech` criado manualmente anteriormente não é importado, modificado nem removido.

São dois estados Terraform intencionais: o primeiro cria o cluster e o kubeconfig; o segundo usa o kubeconfig para criar recursos dentro do cluster. Aplique e destrua os stacks nessa ordem. O PostgreSQL fica sob gestão Terraform, enquanto a Application `postech-api-iac` do Argo CD gerencia apenas a API em `k8s/overlays/local-iac`. O cluster antigo `postech` mantém sua Application `postech-api` e overlay `k8s/overlays/kind`.

O Secret contém senhas geradas pelo provider `random_password` e por isso também existe em texto claro no state Terraform. Mantenha o state local fora do Git e proteja-o como credencial. O PVC usa a StorageClass padrão do Kind (`local-path`) e os dados são locais e descartáveis; destruir o stack de workloads apaga o banco. O lock file de cada ambiente deve ser versionado para fixar as versões dos providers.

O metrics-server usa `--kubelet-insecure-tls` por causa dos certificados de kubelet gerados pelo Kind. Essa configuração é exclusiva para laboratório; em produção, configure a CA de kubelet e um backend de secrets apropriado.

## Executar o ambiente local

Pré-requisitos: Docker Desktop usando Linux containers, Terraform CLI, `kubectl` e os repositórios `POSTECH` e `POSTECH-DB` clonados em pastas irmãs. Execute os comandos na raiz do `POSTECH`, no PowerShell. O provider `tehcyx/kind` cria o cluster usando a biblioteca Kind e a API do Docker; não execute `kind create cluster` manualmente para esse stack. O CLI `kind` é opcional para inspeção.

```powershell
$kindDir = "infra/terraform/environments/local-kind"
$postgresDir = "../POSTECH-DB/infra/terraform/environments/local-postgres"

terraform "-chdir=$kindDir" init
terraform "-chdir=$kindDir" plan
terraform "-chdir=$kindDir" apply
$env:KUBECONFIG = terraform "-chdir=$kindDir" output -raw kubeconfig_path
$env:TF_VAR_kubeconfig_path = $env:KUBECONFIG
kubectl get nodes

terraform "-chdir=$postgresDir" init
terraform "-chdir=$postgresDir" plan
terraform "-chdir=$postgresDir" apply
kubectl get pods,pvc -n postech
kubectl top pods -n postech
```

Revise cada `plan` antes de confirmar `apply`. O primeiro estado cria apenas o cluster e grava o kubeconfig local em `local-kind/kubeconfig`; o segundo usa esse arquivo para criar os recursos dentro dele. O kubeconfig e os states contêm credenciais e estão ignorados pelo Git.

Depois, instale o Argo CD no cluster conforme o README principal e aplique `k8s/argocd/application-local-iac.yaml`. O Argo CD gerencia a API; o Terraform continua sendo o único responsável por namespace, Secret e PostgreSQL.

Para remover o ambiente, destrua primeiro os workloads e depois o cluster, usando os mesmos diretórios e states:

```powershell
terraform "-chdir=$postgresDir" destroy
terraform "-chdir=$kindDir" destroy
Remove-Item Env:KUBECONFIG
```

O destroy do segundo estado apaga o PVC e os dados do PostgreSQL. O destroy do primeiro remove o cluster Kind `postech-iac`, não o cluster preexistente `postech`.

## EKS e PostgreSQL

O ambiente `infra/terraform/environments/aws-k8s` no `POSTECH` cria a rede da aplicação e o EKS:

- VPC com duas sub-redes públicas e duas privadas, distribuídas entre zonas de disponibilidade.
- Cluster EKS com um grupo gerenciado de nós EC2. Para evitar o custo recorrente de NAT Gateway no laboratório, os nós ficam nas sub-redes públicas e recebem IP público; o endpoint público da API EKS é restrito ao CIDR informado em `terraform.tfvars`.
- Tags de sub-rede para descoberta de load balancers do Kubernetes.

O stack `POSTECH-DB/infra/terraform/environments/aws-postgres` cria o RDS em subnets privadas da VPC existente e permite PostgreSQL somente pelo security group do EKS. A senha master é gerenciada pelo RDS no Secrets Manager. O RDS retém backups automáticos por 7 dias e cria um snapshot final ao ser destruído. A pipeline PostgreSQL é independente: ela não é iniciada pela pipeline do `POSTECH`.

Esse ambiente é de laboratório: o RDS não tem Multi-AZ e um novo ciclo de `destroy`/`apply` cria um banco vazio. Snapshots e backups só sobrevivem enquanto a conta AWS e os recursos de backup não forem apagados; um reset diário da conta também pode removê-los. Os nós EC2 são públicos, embora o RDS permaneça em sub-redes privadas. Para produção, use nós privados, NAT ou endpoints VPC, proteção contra exclusão, políticas IAM revisadas e acesso privado ou fortemente restrito ao endpoint EKS.

## Pré-requisitos e criação

É necessário ter Terraform, AWS CLI e credenciais AWS configuradas para uma conta/região com permissões para S3, VPC, EKS, EC2, IAM, RDS e Secrets Manager. O state usa o backend S3 `postech-tfstate-<AWS_ACCOUNT_ID>-<AWS_REGION>`; o workflow do AWS Academy cria esse bucket automaticamente. Para executar Terraform localmente, use o mesmo bucket e a mesma chave remota do workflow.

No PowerShell:

```powershell
Set-Location infra/terraform/environments/aws-k8s
Copy-Item terraform.tfvars.example terraform.tfvars
```

Edite `terraform.tfvars` e troque o IP de exemplo pelo seu IPv4 público de administração, com máscara `/32`. Depois de o bucket ter sido criado pelo workflow, inicialize o backend remoto (a conta ativa no AWS CLI precisa ser a mesma indicada por `AWS_ACCOUNT_ID`):

```powershell
$region = "us-east-1"
$accountId = aws sts get-caller-identity --query Account --output text
$bucket = "postech-tfstate-$accountId-$region"
terraform init `
  "-backend-config=bucket=$bucket" `
  "-backend-config=key=postech/aws-k8s/terraform.tfstate" `
  "-backend-config=region=$region" `
  "-backend-config=encrypt=true" `
  "-backend-config=use_lockfile=true"
terraform fmt -check -recursive
terraform validate
terraform plan
```

O diretório Terraform local e o workflow compartilham o mesmo state S3; não execute `plan`/`apply` concorrentes. Revise o plano e os preços da região antes de executar `terraform apply`. Não faça `apply` sem entender os custos e confirmar a conta AWS selecionada. EKS cobra pelo plano de controle por hora; também há custos para EC2, armazenamento dos nós, RDS, armazenamento/backups, endereços IPv4 públicos e Secrets Manager. Não há NAT Gateway neste ambiente para reduzir custos, mas os recursos ainda geram cobrança enquanto existirem.

Após o provisionamento, use o comando exibido em `terraform output -raw configure_kubectl`, depois valide com `kubectl get nodes`. O Terraform desse repositório cria apenas VPC/EKS. A pipeline do `POSTECH-DB` gerencia o RDS separadamente; execute-a manualmente depois que a VPC e o EKS existirem.

## Conectar a API ao RDS

No fluxo AWS Academy, a operação `deploy` do workflow `Terraform AWS (EKS and API)` espera que o RDS já exista. Ela cria o Kubernetes Secret e aplica os manifestos AWS ao EKS. Para isso, cadastre também o secret `POSTECH_DEMO_PASSWORD` e torne a imagem GHCR pública. A URL do Swagger aparece no resumo do job.

Os passos manuais seguintes são uma alternativa se preferir configurar o cluster localmente; nesse caso, execute-os no diretório `infra/terraform/environments/aws-k8s`, após criar a infraestrutura e configurar `kubectl` para o EKS:

1. Obtenha o endpoint e o usuário do banco:

	```powershell
	$dbHost = aws rds describe-db-instances --db-instance-identifier postech-dev-postgres --query 'DBInstances[0].Endpoint.Address' --output text
	$dbUser = aws rds describe-db-instances --db-instance-identifier postech-dev-postgres --query 'DBInstances[0].MasterUsername' --output text
	```

2. Substitua os dois valores `REPLACE_WITH_...` em `k8s/overlays/aws/rds-config-patch.yaml` por `$dbHost` e `$dbUser`. O endpoint não é uma credencial, mas use o overlay AWS somente no cluster EKS.
3. Crie o namespace e o Secret da aplicação a partir do secret master criado pelo RDS. A senha é lida em memória e não deve ser impressa, commitada ou colocada no ConfigMap:

	```powershell
	$secretArn = aws rds describe-db-instances --db-instance-identifier postech-dev-postgres --query 'DBInstances[0].MasterUserSecret.SecretArn' --output text
	$rdsCredentials = aws secretsmanager get-secret-value --secret-id $secretArn --query SecretString --output text | ConvertFrom-Json
	$djangoSecret = python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
	$webhookToken = python -c "import secrets; print(secrets.token_urlsafe(32))"
	$demoPassword = python -c "import secrets; print(secrets.token_urlsafe(32))"
	kubectl create namespace postech --dry-run=client -o yaml | kubectl apply -f -
	kubectl create secret generic postech-secrets -n postech `
	  --from-literal=SECRET_KEY=$djangoSecret `
	  --from-literal=DB_PASSWORD=$rdsCredentials.password `
	  --from-literal=WEBHOOK_TOKEN=$webhookToken `
	  --from-literal=DEMO_USER_PASSWORD=$demoPassword `
	  --dry-run=client -o yaml | kubectl apply -f -
	Remove-Variable rdsCredentials, djangoSecret, webhookToken, demoPassword, secretArn
	```

4. Se Argo CD ainda não estiver instalado no EKS, instale-o conforme o procedimento da documentação oficial. Depois aplique `kubectl apply -f k8s/argocd/application-aws.yaml` para apontar a Application `postech-api` para `k8s/overlays/aws`.
5. Commit e envie o overlay AWS já preenchido para `main`; Argo CD sincroniza Deployment e ConfigMap. Verifique com `kubectl get pods,hpa -n postech` e `kubectl logs deployment/postech-api -n postech`.

O PostgreSQL local é gerenciado por `POSTECH-DB/infra/terraform/environments/local-postgres`, não pelo overlay Kustomize. O overlay `kind` configura apenas a API para `DB_HOST=postech-db`. O overlay `aws` usa somente a API e o ConfigMap apontando para RDS, sem criar um banco dentro do EKS. Não mantenha os overlays Kind e AWS ativos na mesma Application ao mesmo tempo: ambos gerenciam os mesmos recursos `postech-api`.

A senha do RDS gerenciada pelo Secrets Manager é copiada para um Kubernetes Secret nesta configuração manual; rotação no Secrets Manager exige atualizar esse Secret e reiniciar os pods. Para produção, prefira External Secrets Operator ou Secrets Store CSI Driver com IAM Roles for Service Accounts/Pod Identity.

Para remover manualmente o laboratório, destrua primeiro o PostgreSQL pelo workflow `Terraform PostgreSQL` no repositório `POSTECH-DB`, depois execute `terraform destroy` no diretório EKS. O destroy do banco cria snapshot final e mantém os backups automáticos pelo período configurado, desde que a conta AWS continue disponível.

O deploy Kubernetes local continua documentado no README principal e usa Kind. O workflow normal de CI/CD não acessa a AWS: ele publica a imagem no GHCR e atualiza os overlays GitOps. Para o AWS Academy, o workflow manual `.github/workflows/terraform-aws.yml` no `POSTECH` usa as credenciais temporárias do laboratório. O workflow `Terraform PostgreSQL` no `POSTECH-DB` usa as mesmas credenciais e o mesmo bucket S3, mas um state independente.

### Terraform AWS no AWS Academy

Como o reset do AWS Academy apaga também IAM, S3 e state, não há uma role OIDC ou bucket que sobreviva para o GitHub reutilizar. O fluxo abaixo recria o bucket e a infraestrutura a partir das credenciais temporárias atuais. Você ainda precisa atualizar os três GitHub Secrets quando o Academy emitir um novo conjunto de credenciais; não há como obter automaticamente do portal do Academy credenciais que ainda não foram fornecidas ao GitHub.

1. Inicie o Learner Lab. Em **AWS Details → Show → AWS CLI**, copie os valores temporários para os GitHub Secrets; não os cole no repositório, em workflow inputs, issues ou chats.
2. No GitHub, abra **Settings → Secrets and variables → Actions → Secrets → New repository secret** e cadastre:

   | Secret | Valor |
   |---|---|
   | `AWS_ACCESS_KEY_ID` | `aws_access_key_id` exibido pelo Learner Lab |
   | `AWS_SECRET_ACCESS_KEY` | `aws_secret_access_key` exibido pelo Learner Lab |
   | `AWS_SESSION_TOKEN` | `aws_session_token` exibido pelo Learner Lab |

   São credenciais temporárias: atualize os três secrets sempre que o Learner Lab gerar credenciais novas. Inicie o workflow enquanto elas ainda estiverem válidas; uma aprovação demorada antes do `apply` pode fazer a sessão expirar.
3. Em **Settings → Secrets and variables → Actions → Secrets → New repository secret**, cadastre também:

   | Secret | Valor |
   |---|---|
   | `AWS_ACCOUNT_ID` | ID de 12 dígitos da conta indicada no Learner Lab |
   | `AWS_REGION` | `us-east-1` (ou uma região permitida pelo laboratório) |
   | `EKS_ADMIN_CIDR_JSON` | `["SEU_IP_PUBLICO/32"]` |
   | `POSTECH_DEMO_PASSWORD` | Senha aleatória forte, com pelo menos 24 caracteres, para as contas descartáveis de demonstração |

   O workflow aceita esses valores como secrets; não é necessário cadastrá-los em Variables. `AWS_ACCOUNT_ID` é uma proteção contra executar com as credenciais da conta errada. Ao mudar de conta, atualize-o junto com os três secrets de credenciais. O CIDR restringe o endpoint público do EKS; use somente IPs confiáveis, nunca `0.0.0.0/0`.
   Cadastre `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_ACCOUNT_ID` e `AWS_REGION` também como secrets do repositório `POSTECH-DB`. As pipelines não iniciam umas às outras. Como `POSTECH-DB` é público, o CI usa `github.token` para consultar o repositório; não é necessário configurar um token adicional.
4. Em **Settings → Environments**, crie `aws-lab` nos dois repositórios e configure reviewers obrigatórios.
5. Publique a imagem do container em **GitHub → Packages → `postech` → Package settings → Change visibility → Public**. O cluster precisa baixar a imagem anonimamente; o workflow verifica isso antes de aplicar os manifestos.
6. Para criar um ambiente após o reset diário, execute manualmente e nessa ordem:
   1. No `POSTECH`, **Actions → Terraform AWS (EKS and API) → Run workflow → `provision`**. Isso cria VPC/EKS, sem acessar ou iniciar a pipeline do banco.
   2. No `POSTECH-DB`, **Actions → Terraform PostgreSQL → Run workflow → `plan`** e, após revisar, execute `apply`. Essa pipeline cria o RDS na VPC/EKS existentes.
   3. No `POSTECH`, execute **Terraform AWS (EKS and API) → `deploy`**. Isso configura o Secret e publica a API no EKS.
7. Para recriar uma infraestrutura que ainda existe, execute primeiro `destroy` em **Terraform PostgreSQL**; depois `recreate` em **Terraform AWS (EKS and API)** com `confirm_recreate=DESTROY`; por fim, execute `apply` em **Terraform PostgreSQL** e `deploy` em **Terraform AWS (EKS and API)**. `recreate` não destrói nem cria o RDS. **Os dados anteriores não são restaurados**; snapshots podem desaparecer no reset diário do AWS Academy. Use essa operação somente para dados descartáveis.

O workflow gera uma URL HTTP temporária para `/api/docs/` no resumo do job. O AWS cloud provider provisiona um Classic Load Balancer; enquanto ele existir, pode gerar cobranças. A aplicação está deliberadamente sem TLS para a demonstração: todo o tráfego, inclusive senhas de login e tokens JWT, pode ser observado na rede. Use somente dados e senhas descartáveis, nunca dados reais. O secret `POSTECH_DEMO_PASSWORD` é aplicado às contas seed (`atendente`, `mecanico`, `estoquista`, `admin` e `cliente`); mantenha-o aleatório e nunca o reutilize. O comando de seed não registra mais essa senha nos logs.

O nome do bucket e a chave do state são calculados/definidos pelo workflow; não precisam de GitHub Variable. Se o reset apagar o bucket e o state, a próxima execução começa novamente sem state. O job `plan` remove automaticamente apenas locks com mais de 10 minutos, criados por um runner GitHub, quando não há outras execuções desse workflow ativas, enfileiradas ou aguardando. Locks recentes ou de outra origem causam falha explícita, sem desabilitar o locking. O workflow espera que os recursos da execução anterior também tenham sido apagados; não use um state novo para gerenciar recursos antigos que ainda existam.

Como o endpoint público do EKS é restrito ao CIDR administrativo, o workflow adiciona temporariamente apenas o IP público `/32` do runner GitHub antes das operações `kubectl` e restaura a lista configurada em `EKS_ADMIN_CIDR_JSON` ao final, inclusive quando uma etapa falha. Isso requer permissões `eks:DescribeCluster`, `eks:UpdateClusterConfig` e `eks:DescribeUpdate` na sessão do Learner Lab. O pipeline nunca abre o endpoint para `0.0.0.0/0`; se a atualização de acesso não for permitida, a etapa falha explicitamente e não prossegue com `kubectl`.

O AWS Academy pode restringir IAM, `iam:PassRole`, EKS, VPC, RDS ou Elastic Load Balancing. Neste ambiente, o Terraform referencia a role preexistente `LabRole` para o control plane e os nós, sem tentar criá-la nem anexar policies. Ela precisa confiar em `eks.amazonaws.com` e `ec2.amazonaws.com` e ter permissões equivalentes a `AmazonEKSClusterPolicy`, `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy` e `AmazonEC2ContainerRegistryReadOnly`. O principal temporário do Learner Lab também precisa poder passar essa role para EKS/EC2 e provisionar o load balancer. Se algum requisito não estiver permitido, o workflow falhará com `AccessDenied`; o administrador do laboratório precisa habilitar o serviço/permissão ou será necessário escolher uma arquitetura permitida. EKS, EC2, RDS e o load balancer podem consumir o saldo do laboratório rapidamente e podem demorar para provisionar.

Esse workflow aplica a versão AWS diretamente com `kubectl`; ele não instala Argo CD. Atualizações futuras de imagem feitas pelo CI/GitOps não serão sincronizadas automaticamente no EKS até que Argo CD ou outro fluxo de deploy contínuo seja configurado. Não envie arquivos `.tfstate`, planos Terraform ou credenciais para o Git.