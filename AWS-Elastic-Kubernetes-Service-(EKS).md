## Instalar Docker

```sh
$ curl -fsSL https://get.docker.com -o get-docker.sh; sudo sh get-docker.sh
```

## Instalar AWS CLI
```sh
$ curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
$ unzip awscliv2.zip
$ sudo ./aws/install
```
## Configurar as credenciais

```sh
$ aws configure
AWS Access Key ID [None]: 2386.....7941
AWS Secret Access Key [None]: l5Y5UMSWF64f...........0EXvy5ooHR9ow
Default region name [None]: us-east-1
Default output format [None]: json
```

verifique os arquivos:

```sh 
$ cat ~/.aws/credentials
[default]
aws_access_key_id= ....
aws_secret_access_key= ....
```

```sh
$ cat ~/.aws/config
[default]
region=sa-east-1
output=json
```

## Instalar eksctl e kubectl:

```sh
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

```sh
curl -LO https://storage.googleapis.com/kubernetes-release/release/
curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
kubectl version --client
```

## Para instalar o aws-iam-authenticator no Linux

Baixe o binário aws-iam-authenticator fornecido pelo Amazon EKS no Amazon S3:

```sh
$ curl -o aws-iam-authenticator https://amazon-eks.s3.us-west-2.amazonaws.com/1.16.8/2020-04-16/bin/linux/amd64/aws-iam-authenticator
```
(Opcional) Verifique o binário baixado com a soma de SHA-256 fornecida no mesmo prefixo do bucket.

Faça download da soma de SHA-256 para seu sistema.
```sh
$ curl -o aws-iam-authenticator.sha256 https://amazon-eks.s3.us-west-2.amazonaws.com/1.16.8/2020-04-16/bin/linux/amd64/aws-iam-authenticator.sha256
```
Verifique a soma de SHA-256 para o binário obtido por download.

```sh
$ openssl sha1 -sha256 aws-iam-authenticator
```
Compare a soma da SHA-256 gerada na saída do comando em relação a seu arquivo aws-iam-authenticator.sha256 obtido por download. Os dois devem corresponder.

Aplique permissões de execução ao binário.
```sh
$ chmod +x ./aws-iam-authenticator
```
Copie o binário em uma pasta em seu $PATH. Recomendamos criar um $HOME/bin/aws-iam-authenticator e garantir que $HOME/bin venha primeiro em seu $PATH.

```sh
$ mkdir -p $HOME/bin && cp ./aws-iam-authenticator $HOME/bin/aws-iam-authenticator && export PATH=$PATH:$HOME/bin
```
Adicione $HOME/bin à variável de ambiente PATH.

```sh
$ echo 'export PATH=$PATH:$HOME/bin' >> ~/.bashrc
```
Teste se o binário do aws-iam-authenticator funciona.

```sh
$ aws-iam-authenticator help
$ aws sts get-caller-identity
```
## Criar um cluster (ex: region-code = us-east-1)

```
eksctl create cluster \
 --name default \
 --region sa-east-1 \
 --without-nodegroup
```

## Configure o kubectl para ter acesso ao cluster
```sh
aws eks --region region-code update-kubeconfig --name cluster_name
```
##  Teste sua configuração.

```sh
kubectl get svc
```

```sh
eksctl create nodegroup \
--cluster default \
--version auto \
--name standard-workers \
--node-type t3.medium \
--node-ami auto \
--nodes 3 \
--nodes-min 1 \
--nodes-max 4
```

É  muito importante lembrar de deletar o nodegroup antes de deletar o cluster. Caso contrário, o modelo de execução do cluster continuará ativo consumindo recursos.
 