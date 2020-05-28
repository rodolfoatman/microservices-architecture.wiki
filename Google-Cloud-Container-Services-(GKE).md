## Instalar Docker

```sh
$ curl -fsSL https://get.docker.com -o get-docker.sh; sudo sh get-docker.sh
```

## Instale google cloud SDK


Atualize o YUM com as informações de repositório do Cloud SDK:

```sh
sudo tee -a /etc/yum.repos.d/google-cloud-sdk.repo << EOM
[google-cloud-sdk]
name=Google Cloud SDK
baseurl=https://packages.cloud.google.com/yum/repos/cloud-sdk-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
       https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOM
```

Instale o Cloud SDK:

```sh
yum install google-cloud-sdk \ 
   google-cloud-sdk-app-engine-python \
   google-cloud-sdk-app-engine-python-extras \
   kubectl
```

Crie um cluster do Google Kubernetes Engine e verifique se o kubectl está apontando para o cluster.

```sh
gcloud services enable container.googleapis.com
```

```sh
gcloud container clusters create demo --enable-autoupgrade \
    --enable-autoscaling --min-nodes=3 --max-nodes=10 --num-nodes=5 --zone=us-central1-a
```

```sh
kubectl get nodes
```

Habilite o Google Container Registry (GCR) em seu projeto GCP e configure a CLI do docker para autenticar no GCR:

```sh
gcloud services enable containerregistry.googleapis.com
```

```sh
gcloud auth configure-docker -q
```