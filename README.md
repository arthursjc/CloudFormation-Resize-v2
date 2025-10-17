# 🖼️ AWS CloudFormation – Lambda Image Resize (v2)

**PT-BR** · [ENGLISH BELOW](#english)

Este repositório contém:
- `CloudFormation-Resize.yaml`: Template AWS CloudFormation para criar uma **função Lambda** que redimensiona imagens enviadas a um **bucket S3 de origem**, salvando miniaturas em um **bucket S3 de destino**.
- Instruções completas em **Português** e **Inglês** para preparar os **pré-requisitos**, implantar o stack e testar.

---

## 📌 Funcionalidade (Resumo)
- Cria:
  - **AWS Lambda** (Node.js 20.x, handler `index.handler`), com envs `DEST_BUCKET` e `THUMBNAIL_WIDTH`.
  - **IAM Role** com `AWSLambdaBasicExecutionRole` + policy customizada informada por parâmetro.
  - **Permissão** para o **S3 invocar** a Lambda.
- **Importante:** O template **não configura a notificação do S3** (o bucket é passado por parâmetro). Você precisa **habilitar a notificação** no bucket de origem para acionar a Lambda em eventos `ObjectCreated` (passos abaixo).

---

## ⚙️ Parâmetros do Template
| Parâmetro | Descrição | Exemplo |
|---|---|---|
| `NameLambdaFunction` | Nome da função Lambda | `resize-images-func` |
| `BucketNameOriginal` | Bucket de origem (uploads) | `meu-bucket-original` |
| `BucketNameThumbnail` | Bucket de destino (thumbnails) | `meu-bucket-thumbnail` |
| `IAMLambdaPolicy` | **ARN** de uma policy IAM existente para a Lambda | `arn:aws:iam::123456789012:policy/lambda-resize-storage` |
| `LambdaZipsBucket` | Bucket S3 contendo o ZIP do código | `meu-bucket-lambda-zips` |
| `LambdaZipKey` | Chave do ZIP no bucket | `resize-storage-...zip` |

---

## 🧱 Pré-requisitos e Como Criar (PT-BR)

### 1) Permissões
O usuário/role que fará o deploy deve poder criar **CloudFormation**, **Lambda**, **IAM Role** e **Lambda Permission**. Recomenda-se `AdministratorAccess` durante o deploy.

### 2) Buckets S3
Crie **3 buckets** (podem ser reaproveitados se já existirem):
- **Origem**: recebe uploads das imagens.
- **Destino**: recebe as miniaturas.
- **Deploy**: armazena o **ZIP do código** da Lambda.

**CLI:**
```bash
aws s3 mb s3://meu-bucket-original
aws s3 mb s3://meu-bucket-thumbnail
aws s3 mb s3://meu-bucket-lambda-zips
```

### 3) Código da Lambda
Seu pacote `.zip` deve conter o handler (ex.: `index.mjs` com `export const handler = ...`) e dependências (ex.: `sharp`). Envie-o ao bucket de deploy:
```bash
aws s3 cp resize-lambda.zip s3://meu-bucket-lambda-zips/
```
Ajuste `LambdaZipKey` no template caso o nome seja diferente.

### 4) Policy IAM (exemplo)
Crie uma policy que permita **S3 (get/put/list)** e **CloudWatch Logs**. Exemplo JSON:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup","logs:CreateLogStream","logs:PutLogEvents"],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject","s3:PutObject","s3:ListBucket"],
      "Resource": "*"
    }
  ]
}
```
Crie no IAM e informe o **ARN** em `IAMLambdaPolicy`.

---

## 🚀 Deploy

### Via Console
1. CloudFormation → **Create stack** → *With new resources*.
2. Envie `CloudFormation-Resize.yaml`.
3. Informe os parâmetros e **Create stack**.

### Via CLI
```bash
aws cloudformation deploy   --template-file CloudFormation-Resize.yaml   --stack-name lambda-resize-stack   --parameter-overrides     NameLambdaFunction=resize-images-func     BucketNameOriginal=meu-bucket-original     BucketNameThumbnail=meu-bucket-thumbnail     IAMLambdaPolicy=arn:aws:iam::123456789012:policy/lambda-resize-storage     LambdaZipsBucket=meu-bucket-lambda-zips     LambdaZipKey=resize-lambda.zip   --capabilities CAPABILITY_NAMED_IAM
```

> **Dica:** você pode usar `aws cloudformation package` / `deploy` para publicar o zip automaticamente.

---

## 🔔 Habilitar o gatilho S3 → Lambda (necessário)
Com o stack criado, habilite a **notificação** no bucket de origem.

**Console:** S3 → *bucket de origem* → **Properties** → **Event notifications** → **Create** → evento `All object create events` → destino **Lambda** (sua função).

**CLI:**
```bash
aws s3api put-bucket-notification-configuration   --bucket MEU_BUCKET_ORIGINAL   --notification-configuration '{
    "LambdaFunctionConfigurations": [{
      "Id": "InvokeResizeLambdaOnCreate",
      "LambdaFunctionArn": "arn:aws:lambda:REGIAO:ACCOUNT_ID:function:NOME_FUNCAO",
      "Events": ["s3:ObjectCreated:*"]
    }]
  }'
```

---

## 🧪 Teste
1. Suba `foto.jpg` no bucket **Origem**.
2. Verifique no bucket **Destino** o arquivo reduzido (ex.: `thumb-foto.jpg`).
3. Logs: **CloudWatch → Log groups → /aws/lambda/NOME_DA_FUNÇÃO**.

---

## 🧰 Limpeza
```bash
aws cloudformation delete-stack --stack-name lambda-resize-stack
```

---

## Licença
MIT.

---

# ENGLISH

This repository contains:
- `CloudFormation-Resize.yaml`: An AWS CloudFormation template to create a **Lambda function** that resizes images uploaded to a **source S3 bucket**, saving thumbnails to a **destination S3 bucket**.
- Full **Portuguese** and **English** instructions to set up **prerequisites**, deploy the stack, and test it.

## What it does
- Creates:
  - **AWS Lambda** (Node.js 20.x, handler `index.handler`) with envs `DEST_BUCKET`, `THUMBNAIL_WIDTH`.
  - **IAM Role** with `AWSLambdaBasicExecutionRole` + custom policy passed as a parameter.
  - **Permission** for **S3 to invoke** the Lambda.
- **Note:** The template **does not configure S3 notifications** (bucket is parameterized). You must **enable the notification** on the source bucket to trigger the Lambda on `ObjectCreated` events (see below).

## Template Parameters
See the table above (same names) — provide your bucket names, the policy ARN, and the code ZIP location (bucket/key).

## Prerequisites (EN)
1) **Permissions**: Ability to create CloudFormation, Lambda, IAM Role and Lambda Permission (AdministratorAccess recommended during deployment).  
2) **S3 Buckets**: create three buckets (Source, Destination, Deploy).  
3) **Lambda Code**: upload your zipped handler+deps (e.g., `sharp`) to the Deploy bucket; set `LambdaZipKey`.  
4) **IAM Policy**: allow S3 (get/put/list) and CloudWatch Logs; pass its **ARN** in `IAMLambdaPolicy`.

## Deploy
- **Console**: Create stack with `CloudFormation-Resize.yaml`, fill parameters, create.
- **CLI**: see the PT-BR `aws cloudformation deploy` example above.

## Enable S3 → Lambda trigger
After the stack is created, configure a **bucket notification** on the **source bucket** for `s3:ObjectCreated:*`, targeting your Lambda (Console or CLI shown above).

## Test
Upload an image to the **Source** bucket, confirm the resized image in the **Destination** bucket, and check **CloudWatch Logs**.

## Cleanup
Delete the CloudFormation stack to remove created resources.

## License
MIT.
