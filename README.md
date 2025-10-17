# 🖼️ AWS CloudFormation – Lambda Image Resize (v2)

Este projeto cria uma automação completa para **redimensionamento de imagens** utilizando **AWS Lambda e S3**.  
Quando um arquivo é enviado para o bucket de origem, uma função Lambda é acionada automaticamente, redimensiona a imagem (gerando uma miniatura) e grava o resultado em outro bucket S3 de destino.

---

## 📌 Funcionalidade

- Criação automática de:
  - Função **AWS Lambda** (Node.js 22.x)
  - **Role IAM** com permissões S3 e CloudWatch Logs
  - **Permissão S3 → Lambda** para evento `ObjectCreated`
- Redimensiona imagens automaticamente no upload
- Armazena as miniaturas em um bucket separado
- Gera logs no **CloudWatch Logs**

---

## 🧩 Arquitetura

```mermaid
graph TD
    A[Usuário faz upload de imagem] --> B[S3 Bucket Original]
    B -->|Evento ObjectCreated| C[Lambda Resize]
    C -->|Cria versão reduzida| D[S3 Bucket Thumbnail]
    C --> E[Logs no CloudWatch]
```

---

## ⚙️ Parâmetros do Template

| Parâmetro | Descrição | Exemplo |
|------------|------------|---------|
| `NameLambdaFunction` | Nome da função Lambda criada | `resize-images-func` |
| `BucketNameOriginal` | Nome do bucket de origem (upload das imagens) | `meu-bucket-original` |
| `BucketNameThumbnail` | Nome do bucket de destino (miniaturas) | `meu-bucket-thumbnail` |
| `IAMLambdaPolicy` | ARN da política IAM que permite acesso ao S3 | `arn:aws:iam::123456789012:policy/lambda-genesis-storage` |
| `LambdaZipsBucket` | Bucket S3 contendo o ZIP do código da Lambda | `meu-bucket-lambda-zips` |

---

## 🧱 Pré-requisitos e Como Criar

Antes de rodar o CloudFormation, é necessário preparar alguns recursos e permissões na AWS.

### 1️⃣ Conta e Permissões AWS

O usuário ou role que criará o stack precisa ter:

- Permissão para criar recursos via **CloudFormation**.
- Permissão para criar **Funções Lambda**, **IAM Roles** e **S3 buckets**.
- Permissões recomendadas:
  - `cloudformation:*`
  - `iam:*`
  - `lambda:*`
  - `s3:*`
  - `logs:*`

**Como garantir isso:**
- Se você for administrador da conta, já possui essas permissões.
- Caso contrário, solicite a um administrador que associe a política **AdministratorAccess** temporariamente ao seu usuário.

---

### 2️⃣ Criar os Buckets S3

Você precisará de **três buckets**:

| Bucket | Função | Deve conter |
|---------|--------|-------------|
| Bucket Original | Recebe as imagens originais enviadas | Upload manual ou via app |
| Bucket Thumbnail | Recebe as miniaturas geradas pela Lambda | Automático |
| Bucket Lambda ZIP | Contém o arquivo `.zip` com o código da função | Upload do código Lambda |

#### Como criar via Console:
1. Acesse o **AWS S3 Console**.
2. Clique em **Create bucket**.
3. Dê um nome (ex: `meu-bucket-original`).
4. Mantenha as opções padrão e finalize.
5. Repita o processo para os outros dois buckets.

#### Como criar via CLI:
```bash
aws s3 mb s3://meu-bucket-original
aws s3 mb s3://meu-bucket-thumbnail
aws s3 mb s3://meu-bucket-lambda-zips
```

---

### 3️⃣ Código da Função Lambda

O CloudFormation espera que o arquivo ZIP com o código da função esteja em um bucket S3.

#### Estrutura esperada do código:
O código deve conter:
- `index.js` com lógica de redimensionamento (usando `sharp` ou `jimp`).
- `package.json` com as dependências.

#### Exemplo básico de `index.js`:
```javascript
const AWS = require('aws-sdk');
const S3 = new AWS.S3();
const Sharp = require('sharp');

exports.handler = async (event) => {
  const srcBucket = event.Records[0].s3.bucket.name;
  const srcKey = event.Records[0].s3.object.key;
  const dstBucket = process.env.DEST_BUCKET;
  const dstKey = `thumb-${srcKey}`;
  const width = parseInt(process.env.THUMBNAIL_WIDTH);

  const image = await S3.getObject({ Bucket: srcBucket, Key: srcKey }).promise();
  const resized = await Sharp(image.Body).resize(width).toBuffer();
  await S3.putObject({ Bucket: dstBucket, Key: dstKey, Body: resized }).promise();

  return `Imagem redimensionada salva como ${dstKey}`;
};
```

#### Como empacotar:
```bash
zip -r resize-lambda.zip index.js node_modules/
```

#### Como enviar para o bucket:
```bash
aws s3 cp resize-lambda.zip s3://meu-bucket-lambda-zips/
```

> ⚠️ O nome do arquivo no bucket deve corresponder ao indicado no YAML (`genesis-storage-951dbf5c-9db9-4e1f-a474-1486c144bd25.zip`), ou você pode ajustar o nome no template antes do deploy.

---

### 4️⃣ Criar a Política IAM da Lambda

A Lambda precisa de uma política que permita ler e gravar em buckets S3 e gerar logs no CloudWatch.

#### Criação via Console:
1. Vá em **IAM → Policies → Create policy**.
2. Escolha **JSON** e cole o conteúdo abaixo:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": "*"
    }
  ]
}
```
3. Clique em **Next** → **Next** → **Create policy**.
4. Copie o **ARN** da política criada (ex: `arn:aws:iam::123456789012:policy/lambda-genesis-storage`).

#### Criação via CLI:
```bash
aws iam create-policy   --policy-name lambda-genesis-storage   --policy-document file://lambda-policy.json
```

---

## 🚀 Como Implantar o Template

### Via Console
1. Vá em **AWS CloudFormation → Create stack → With new resources (standard)**.
2. Faça upload do arquivo `CloudFormation-Resize-v2.yaml`.
3. Preencha os parâmetros:
   - `NameLambdaFunction`: Nome da Lambda.
   - `BucketNameOriginal`: Nome do bucket original.
   - `BucketNameThumbnail`: Nome do bucket thumbnail.
   - `IAMLambdaPolicy`: ARN da política criada.
   - `LambdaZipsBucket`: Nome do bucket com o arquivo ZIP.
4. Clique em **Next** → **Next** → **Create Stack**.

---

### Via AWS CLI
```bash
aws cloudformation deploy   --template-file CloudFormation-Resize-v2.yaml   --stack-name lambda-resize-stack   --parameter-overrides       NameLambdaFunction=resize-images-func       BucketNameOriginal=meu-bucket-original       BucketNameThumbnail=meu-bucket-thumbnail       IAMLambdaPolicy=arn:aws:iam::123456789012:policy/lambda-genesis-storage       LambdaZipsBucket=meu-bucket-lambda-zips   --capabilities CAPABILITY_NAMED_IAM
```

---

## 🧪 Testando o Ambiente

1. Envie uma imagem (`foto.jpg`) para o bucket de origem.
2. Aguarde alguns segundos.
3. A versão reduzida (`thumb-foto.jpg`) aparecerá no bucket de destino.
4. Confira os logs da execução em:
   - **CloudWatch → Logs → Log groups → /aws/lambda/NOME_DA_FUNÇÃO**

---

## 🧰 Limpeza do Ambiente

Para remover todos os recursos criados:

```bash
aws cloudformation delete-stack --stack-name lambda-resize-stack
```

Isso apagará automaticamente a função Lambda, roles, permissões e eventos S3.

---

## 📄 Licença

Distribuído sob licença **MIT**.  
Você pode modificar, reutilizar e distribuir livremente.

---

## ✍️ Autor

**Arthur Gomes**  
Infraestrutura Cloud & FinOps  
[LinkedIn](https://www.linkedin.com/in/arthur-augusto-andrade-gomes)
