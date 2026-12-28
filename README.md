# terraform-aws-local

Projeto de estudos de Terraform com uma AWS simulada na própria máquina, sem precisar de conta na nuvem e sem custo.

## O que é criado

- **Bucket S3** `meus-uploads`, com versionamento
- **Fila SQS** `processar-uploads`
- **Dead-letter queue** `processar-uploads-dlq`: recebe as mensagens que falharam 3 vezes

## Ferramentas

- [MiniStack](https://github.com/ministackorg/ministack): emula os serviços da AWS
- [StackPort](https://github.com/DaviReisVieira/stackport): painel web para ver os recursos

## Pré-requisitos

- [Terraform](https://developer.hashicorp.com/terraform/install)
- [Docker](https://docs.docker.com/get-docker/) em execução
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), só para testar pelo terminal

## Como usar

### 1. Suba o emulador e o painel

```bash
docker network create aws-local

docker run -d --name ministack --network aws-local \
  -p 127.0.0.1:4566:4566 \
  ministackorg/ministack

docker run -d --name stackport --network aws-local \
  -p 127.0.0.1:8080:8080 \
  -e AWS_ENDPOINT_URL=http://ministack:4566 \
  -e AWS_ACCESS_KEY_ID=test \
  -e AWS_SECRET_ACCESS_KEY=test \
  -e STACKPORT_ALLOW_WRITES=false \
  davireis/stackport
```

Confira se o emulador respondeu:

```bash
curl http://127.0.0.1:4566/_ministack/health
```

Nas próximas vezes, basta `docker start ministack stackport`.

### 2. Crie os recursos

```bash
terraform init
terraform plan
terraform apply
```

### 3. Veja no painel

Abra http://localhost:8080 para navegar no bucket, abrir os arquivos e ver as filas.

O painel está em modo leitura: a ideia é olhar por ele e mudar sempre pelo código, para a infraestrutura não ficar diferente do que está no Terraform.

## Como testar

Este atalho aponta a AWS CLI para o emulador e vale só no terminal atual:

```bash
awsl() {
  AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1 \
    aws --endpoint-url=http://127.0.0.1:4566 "$@"
}
```

### Versionamento do S3

Envie o mesmo arquivo duas vezes e liste as versões:

```bash
echo "v1" > nota.txt && awsl s3 cp nota.txt s3://meus-uploads/
echo "v2" > nota.txt && awsl s3 cp nota.txt s3://meus-uploads/
awsl s3api list-object-versions --bucket meus-uploads
```

Para recuperar a versão antiga, use o `VersionId` dela:

```bash
awsl s3api get-object --bucket meus-uploads --key nota.txt --version-id ID_DA_VERSAO antiga.txt
```

### Dead-letter queue

Receba a mensagem sem confirmar. Depois de três tentativas, ela vai para a `processar-uploads-dlq`:

```bash
URL=$(terraform output -raw queue_url)
awsl sqs send-message --queue-url "$URL" --message-body "nota.txt"

for i in 1 2 3 4; do
  awsl sqs receive-message --queue-url "$URL" --visibility-timeout 0
done
```

## Cuidado para não usar a AWS real

- Mantenha `access_key = "test"`, `secret_key = "test"` e o bloco `endpoints` no provider. Sem eles, o Terraform pode usar as credenciais reais da máquina.
- Use `awsl` em vez de `aws`. Sem o `--endpoint-url`, a AWS CLI fala com a conta real.
- Não remova o `AWS_ENDPOINT_URL` do StackPort nem monte o `~/.aws` no container.

## Outputs

| Nome | Descrição |
| --- | --- |
| `bucket_name` | Nome do bucket S3 |
| `queue_url` | URL da fila principal |

## Como remover

```bash
docker rm -f stackport ministack
docker network rm aws-local
```

O emulador pode voltar vazio depois de reiniciado ou recriado. Nesse caso, o próximo `terraform plan` propõe criar tudo de novo.

## Conceitos praticados

- Provider da AWS apontando para um emulador local
- Dependência entre recursos por referência
- Versionamento de objetos no S3
- Filas SQS com dead-letter queue
- `jsonencode` para gerar políticas em JSON