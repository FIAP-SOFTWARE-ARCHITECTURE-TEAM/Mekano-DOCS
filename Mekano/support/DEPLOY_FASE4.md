# Primeiro deploy da fase 4

Roteiro montado a partir dos workflows e do Terraform em 22/12/2026. **Nada daqui foi executado na AWS.** Comandos em PowerShell. Nenhum valor secreto entra em arquivo versionado nem no chat.

```powershell
$O = "FIAP-SOFTWARE-ARCHITECTURE-TEAM"
$OS = "$O/Mekano-OS-Service-API"
$S = "$O/Mekano-Serverless"
$E = "$O/Mekano-Execution-Service-API"
$B = "$O/Mekano-Billing-Service-API"
```

Não mergeie nenhum PR para a `main` antes do passo indicado: o merge dispara o deploy em Billing, Registry, Supplies, Execution e OS. No Serverless o merge não faz deploy.

## 0. O que já existe na AWS (só leitura)

```powershell
aws login
aws sts get-caller-identity
aws eks list-clusters --region us-east-1
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=mekano-vpc" --query "Vpcs[].VpcId" --region us-east-1
aws s3 ls | Select-String mekano
aws iam list-roles --query "Roles[?contains(RoleName,'mekano')].Arn"
aws secretsmanager list-secrets --query "SecretList[?starts_with(Name,'mekano/')].Name" --region us-east-1
```

**Pare aqui se já houver um cluster `mekano-eks` ou uma VPC `mekano-vpc` criados fora do Terraform do repositório do OS.** O passo 2 entraria em conflito com eles. O `kubectl` desta máquina aponta para um `mekano-eks`, então é provável que exista.

Também precisam existir:

| Recurso | Usado por |
|---|---|
| Bucket `mekano-terraform-state-us-east-1` | OS, Billing, Registry, Supplies, Execution (ou a variável `TF_STATE_BUCKET`) |
| Bucket `mekano-k8s-tfstate-giovanni-admin` | Serverless (fixo no `deploy.yml`) |
| Role `mekano-lambda-auth-github-actions` | Serverless (fixa no `deploy.yml`; criada por `infra/bootstrap`) |
| Role OIDC do GitHub para os serviços | `AWS_ROLE_ARN`; a relação de confiança precisa aceitar **cada repositório** |

## 1. Cadastros no GitHub

Organização (pela página de segredos): `GHCR_PULL_TOKEN`, token clássico só com `read:packages`, acesso a repositórios públicos.

```powershell
$role = "<ARN da role OIDC>"
"Billing-Service-API","Execution-Service-API","infrastructure-Observability" | % { gh variable set AWS_ROLE_ARN -R "$O/Mekano-$_" -b $role }
```

A role que cria o cluster já vira administradora dele. Se os outros serviços usarem **outra** role para o deploy, informe-a:

```powershell
gh variable set EKS_ADMIN_PRINCIPAL_ARNS -R $OS -b "[`"<ARN da outra role>`"]"
```

Billing (os `gh secret set` pedem o valor na tela):

```powershell
gh secret set MERCADO_PAGO_ACCESS_TOKEN -R $B
gh secret set MERCADO_PAGO_WEBHOOK_SECRET -R $B
gh secret set EVOLUTION_API_KEY -R $B
gh variable set EVOLUTION_API_URL -R $B -b "<url>"
gh variable set BILLING_NUMERO_RECEPCAO -R $B -b "<numero>"
gh variable set MERCADO_PAGO_USER_ID -R $B -b "<id>"
gh variable set MERCADO_PAGO_EXTERNAL_POS_ID -R $B -b "<pos>"
gh variable set REGISTRY_API_URL -R $B -b "http://mekano-registry-service.mekano.svc.cluster.local/api/v4"
gh variable set OS_API_URL -R $B -b "http://mekano-os-service.mekano.svc.cluster.local/api/v1"
```

Registry, que consulta a OS antes de excluir cliente ou peça (RN-031):

```powershell
gh variable set OS_API_URL -R "$O/Mekano-Registry-Service-API" -b "http://mekano-os-service.mekano.svc.cluster.local/api/v1"
```

O `AUTH_API_URL` do Registry é gravado no passo 5, junto com os demais.

Observabilidade, com uma senha nova de 12 ou mais caracteres:

```powershell
gh secret set GRAFANA_ADMIN_PASSWORD -R "$O/Mekano-infrastructure-Observability"
```

O PR de observabilidade do OS (#17) vai para a `develop` e precisa estar mergeado antes do release do passo 7.

## 2. Rede e cluster (OS, a partir da `develop`)

```powershell
gh workflow run infra-shared.yml -R $OS -f stack=network -f action=plan
gh run watch -R $OS        # leia o plano antes de aplicar
gh workflow run infra-shared.yml -R $OS -f stack=network -f action=apply
gh workflow run infra-shared.yml -R $OS -f stack=cluster -f action=plan
gh workflow run infra-shared.yml -R $OS -f stack=cluster -f action=apply
```

Espere cada execução terminar antes da seguinte. A partir daqui há custo por hora (EKS, nós, balanceadores e, no passo 3, RDS).

## 3. Bancos

```powershell
gh workflow run infra-database.yml -R $OS -f action=apply
"Billing-Service-API","Registry-Service-API","Supplies-Purchase-Request-Service-API" | % {
  gh workflow run infra-database.yml -R "$O/Mekano-$_" -f action=apply
}
```

O Execution só ganha o workflow de banco na `main` depois do merge do PR #5 (passo 7).

## 4. Serverless

Com o PR #13 aprovado:

```powershell
gh variable set REGISTRY_API_URL -R $S -b "http://registry.invalid/api/v4"   # provisório
gh pr merge 13 -R $S --merge
gh workflow run deploy.yml -R $S --ref main -f action=deploy
```

## 5. Chaves e segredos

Só depois do passo 4, que cria os segredos vazios. Na pasta `Mekano-Serverless`, com a `main` atualizada:

```powershell
./scripts/generate-keys.ps1 -Environment dev
aws secretsmanager put-secret-value --secret-id mekano/dev/auth/login-hmac --secret-string (openssl rand -hex 32)
"execution","registry","billing","os","supplies-purchase","estoque" | % {
  aws secretsmanager put-secret-value --secret-id "mekano/dev/auth/servico/$_" --secret-string (openssl rand -hex 32)
}
Remove-Item -Recurse -Force .keys   # apaga a chave privada local
```

Grave a URL do API Gateway, que aparece na saída do Terraform no log do deploy:

```powershell
$auth = "<url do API Gateway>"
"OS-Service-API","Registry-Service-API","Billing-Service-API","Supplies-Purchase-Request-Service-API","Execution-Service-API" | % {
  gh variable set AUTH_API_URL -R "$O/Mekano-$_" -b $auth
}
```

## 6. Registry e segundo deploy do Serverless

```powershell
gh pr merge 11 -R "$O/Mekano-Registry-Service-API" --squash    # dispara o CD
```

O resumo do workflow mostra a URL do balanceador interno. Então:

```powershell
gh variable set REGISTRY_API_URL -R $S -b "http://<hostname-do-NLB>/api/v4"
gh workflow run deploy.yml -R $S --ref main -f action=deploy
```

Até a OS ser implantada (fim do passo 7), excluir cliente ou peça responde 503. É esperado.

**Teste um login antes de seguir.** É aqui que se confirma se a Lambda alcança o Registry.

## 7. Demais serviços

Um por vez, esperando o CD terminar.

```powershell
gh pr merge 12 -R "$O/Mekano-Supplies-Purchase-Request-Service-API" --squash
gh pr merge 10 -R $B --squash
gh pr merge 5  -R $E --squash
```

No Execution, o primeiro CD deve falhar por falta das tabelas DynamoDB:

```powershell
gh workflow run infra-database.yml -R $E -f action=apply
gh run rerun <id-do-CD> -R $E --failed
```

OS por último, porque a `main` está atrás da `develop`:

```powershell
gh pr create -R $OS --base main --head develop --title "Release fase 4" --body "develop -> main"
gh pr merge <numero> -R $OS --merge      # depois da aprovação
```

## 8. Observabilidade (depois dos serviços)

A pilha roda no próprio cluster (ADR-026). Cadastre antes o secret `GRAFANA_ADMIN_PASSWORD` (passo 1); `GF_SMTP_USER` e `GF_SMTP_PASSWORD` são opcionais e servem para o envio dos alertas por e-mail. A role precisa aceitar este repositório e o environment escolhido, e ter acesso ao cluster.

```powershell
$OBS = "$O/Mekano-infrastructure-Observability"
gh pr merge 8 -R $OBS --merge
gh workflow run cd.yml -R $OBS --ref main -f environment=prod
```

O Grafana não é público. Para acessar:

```powershell
kubectl -n observability get svc
kubectl -n observability port-forward svc/grafana 3000:3000
```

Se a pilha antiga de ECS ainda existir na AWS, destrua-a com o Terraform do commit `367a0db` do repositório de observabilidade.

## 9. Depois do vídeo

Destrua os recursos para parar a cobrança, na ordem inversa: serviços, bancos, cluster e rede.
