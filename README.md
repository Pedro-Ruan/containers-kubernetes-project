# Containers & Kubernetes Project

Projeto desenvolvido para a disciplina de Containers & Kubernetes.

## Objetivo

Criar duas aplicações web utilizando:

- Nginx
- Apache HTTP Server

Containerizadas com Docker e posteriormente orquestradas utilizando Kubernetes.

## Tecnologias

- Docker Desktop
- Dockerfile
- Nginx
- Apache HTTP Server
- Kubernetes (em desenvolvimento)

## Estrutura do projeto

```text
docker/
├── nginx/
│   ├── Dockerfile
│   └── index.html
│
└── apache/
    ├── Dockerfile
    └── index.html
```

## Como executar

### Build da imagem do Nginx

```bash
docker build -t meu-nginx:v1 .
```

### Executar o container

```bash
docker run -d --name meu-nginx-container -p 8080:80 meu-nginx:v1
```

---

### Build da imagem Apache

```bash
docker build -t meu-apache:v1 .
```

### Executar o container

```bash
docker run -d --name meu-apache-container -p 8081:80 meu-apache:v1
```

## Status

- ✅ Planejamento
- ✅ Configuração do ambiente
- ✅ Docker
- ⏳ Kubernetes
- ⏳ Documentação final