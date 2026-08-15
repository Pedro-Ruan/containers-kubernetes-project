# Containers & Kubernetes Project

Projeto desenvolvido para a disciplina de Containers & Kubernetes.

## Objetivo

Criar duas aplicações web utilizando:

* Nginx
* Apache HTTP Server

As aplicações são inicialmente containerizadas com Docker e posteriormente orquestradas utilizando Kubernetes, demonstrando a execução simultânea, isolamento, gerenciamento e resiliência dos serviços em um mesmo cluster.

O projeto consiste em uma Prova de Conceito (PoC) para a empresa fictícia **Web Solutions Ltda.**, demonstrando uma possível migração de uma infraestrutura baseada em máquinas virtuais tradicionais para uma arquitetura baseada em containers e orquestração com Kubernetes.

## Tecnologias

* Docker Desktop
* Dockerfile
* Nginx
* Apache HTTP Server
* Kubernetes
* kubectl
* YAML
* GitHub

## Estrutura do projeto

```text
containers-kubernetes-project/
│
├── .gitignore
├── README.md
├── ROADMAP.md
│
├── docker/
│   ├── apache/
│   │   ├── .dockerignore
│   │   ├── Dockerfile
│   │   └── index.html
│   │
│   └── nginx/
│       ├── .dockerignore
│       ├── Dockerfile
│       └── index.html
│
├── docs/
│
├── kubernetes/
│   ├── apache/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   │
│   └── nginx/
│       ├── deployment.yaml
│       └── service.yaml
│
└── prints/
```

## Docker

As aplicações foram containerizadas utilizando imagens oficiais do Nginx e Apache HTTP Server como base.

Cada aplicação possui seu próprio `Dockerfile` e uma página HTML personalizada para validação.

### Nginx

Diretório:

```text
docker/nginx/
```

Build da imagem:

```bash
cd docker/nginx
docker build -t meu-nginx:v1 .
```

Executar o container:

```bash
docker run -d --name meu-nginx-container -p 8080:80 meu-nginx:v1
```

A aplicação pode ser acessada em:

```text
http://localhost:8080
```

### Apache HTTP Server

Diretório:

```text
docker/apache/
```

Build da imagem:

```bash
cd docker/apache
docker build -t meu-apache:v1 .
```

Executar o container:

```bash
docker run -d --name meu-apache-container -p 8081:80 meu-apache:v1
```

A aplicação pode ser acessada em:

```text
http://localhost:8081
```

## Kubernetes

Após a validação das aplicações utilizando Docker, os serviços foram implantados em um cluster Kubernetes local utilizando o Kubernetes disponibilizado pelo Docker Desktop.

Cada aplicação possui seu próprio `Deployment` e `Service`, permitindo que sejam gerenciadas e escaladas de forma independente.

### Nginx

Manifestos:

```text
kubernetes/nginx/
├── deployment.yaml
└── service.yaml
```

Aplicar o Deployment:

```bash
kubectl apply -f kubernetes/nginx/deployment.yaml
```

Aplicar o Service:

```bash
kubectl apply -f kubernetes/nginx/service.yaml
```

### Apache

Manifestos:

```text
kubernetes/apache/
├── deployment.yaml
└── service.yaml
```

Aplicar o Deployment:

```bash
kubectl apply -f kubernetes/apache/deployment.yaml
```

Aplicar o Service:

```bash
kubectl apply -f kubernetes/apache/service.yaml
```

## Verificação do cluster

Para verificar os Deployments:

```bash
kubectl get deployments
```

Para verificar os Pods:

```bash
kubectl get pods
```

Para visualizar informações adicionais dos Pods:

```bash
kubectl get pods -o wide
```

Para verificar os Services:

```bash
kubectl get services
```

Para visualizar todos os recursos relacionados:

```bash
kubectl get all
```

## Acesso às aplicações

Para realizar a demonstração local das aplicações, foi utilizado o recurso `kubectl port-forward`.

### Nginx

Executar:

```bash
kubectl port-forward service/nginx-service 8080:80
```

Acessar no navegador:

```text
http://localhost:8080
```

### Apache

Executar:

```bash
kubectl port-forward service/apache-service 8081:80
```

Acessar no navegador:

```text
http://localhost:8081
```

Dessa forma, as duas aplicações podem ser executadas simultaneamente e acessadas por portas diferentes no ambiente local.

## Arquitetura

A arquitetura implementada utiliza dois Deployments independentes dentro do mesmo cluster Kubernetes:

```text
                    Kubernetes
                        │
             ┌──────────┴──────────┐
             │                     │
          Nginx                  Apache
             │                     │
        Deployment            Deployment
             │                     │
           Pod                   Pod
             │                     │
          Service               Service
             │                     │
     port-forward 8080     port-forward 8081
             │                     │
       localhost:8080       localhost:8081
```

Cada Deployment possui seu próprio conjunto de labels e seletores, permitindo que o respectivo Service encaminhe o tráfego para o Pod correto.

O Service do Nginx foi configurado como `NodePort`, utilizando a porta `30080`. O Service do Apache permanece como `ClusterIP`, sendo acessado localmente através de `kubectl port-forward`.

## Teste de resiliência

Foi realizado um teste de recuperação automática do Kubernetes.

Primeiramente, foi identificado o Pod do Nginx:

```bash
kubectl get pods
```

Em seguida, o Pod foi removido manualmente utilizando seu nome atual:

```bash
kubectl delete pod <nome-do-pod-nginx>
```

Como o Pod pertence a um Deployment configurado com uma réplica, o Kubernetes identificou que o estado desejado não estava sendo atendido e criou automaticamente um novo Pod.

A recuperação foi validada utilizando:

```bash
kubectl get pods
```

e:

```bash
kubectl get pods -o wide
```

Também foi verificado que o Service passou a apontar para o novo Pod através do endpoint correspondente.

Esse teste demonstra uma das características importantes da orquestração com Kubernetes: a capacidade de manter o estado desejado da aplicação e recuperar automaticamente um Pod que foi removido.

## Status do projeto

**Projeto concluído e pronto para entrega.** ✅

* ✅ Planejamento
* ✅ Configuração do ambiente
* ✅ Docker
* ✅ Dockerfiles
* ✅ Imagens personalizadas
* ✅ Páginas HTML de validação
* ✅ Kubernetes
* ✅ Deployments
* ✅ Services
* ✅ Validação dos Pods
* ✅ Validação dos Services
* ✅ Execução simultânea do Nginx e Apache
* ✅ Teste de resiliência do Kubernetes
* ✅ Documentação conceitual
* ✅ Documentação em PDF
* ✅ Evidências e prints
* ✅ README
* ✅ ROADMAP
* ✅ Issues e planejamento no GitHub
* ✅ Vídeo Pitch
* ✅ Revisão final
* ✅ Materiais de entrega separados
* ✅ Projeto finalizado
