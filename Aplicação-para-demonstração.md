## Clone a aplicação

Primeiro baixe a aplicação de exemplo:

```sh
git clone https://github.com/GoogleCloudPlatform/microservices-demo
```

Siga as instruções para configuração da nuvem de interesse:

AWS: [Tutorial](https://github.com/rodolfoatman/microservices-architecture/wiki/AWS-Elastic-Kubernetes-Service-(EKS)) | GCP:[Tutorial](https://github.com/rodolfoatman/microservices-architecture/wiki/Google-Cloud-Container-Services-(GKE))

## Suba a aplicação

Navegue até a pasta e execute o comando para subir a aplicação na nuvem:

```sh
cd microservices-demo/
kubectl apply -f release/kubernetes-manifests.yaml 
```



