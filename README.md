# Lab de Observabilidade com Kubernetes, Helm, Prometheus e Blackbox Exporter

## Visão geral

Este projeto foi criado para estudar monitoramento de aplicações em Kubernetes utilizando **Minikube**, **Helm**, **Prometheus** e **Blackbox Exporter**.

## Objetivo

O objetivo deste laboratório foi:

1. criar um cluster Kubernetes local com Minikube
2. subir uma aplicação simples com Deployment e Service
3. instalar o Prometheus via Helm
4. instalar o Blackbox Exporter via Helm
5. configurar probes HTTP, TCP e DNS contra o NGINX
6. validar os testes pelo terminal e pela UI do Prometheus
7. entender o fluxo entre Helm, Prometheus Operator, ServiceMonitor e Blackbox Exporter

## Tecnologias utilizadas

- **Kubernetes**
- **Minikube**
- **Helm**
- **Prometheus**
- **Prometheus Operator**
- **Blackbox Exporter**
- **NGINX**

---

## Arquitetura da POC

O fluxo geral do laboratório é o seguinte:

1. o **NGINX** é implantado no cluster como aplicação alvo
2. o **Service do NGINX** fornece um endereço interno estável para acesso
3. o **Blackbox Exporter** é implantado com módulos de probe
4. o **Prometheus**, instalado com `kube-prometheus-stack`, descobre os `ServiceMonitor`
5. o **Prometheus** chama o endpoint `/probe` do Blackbox Exporter
6. o **Blackbox** executa o teste configurado contra o alvo
7. o **Prometheus** coleta métricas como `probe_success` e `probe_duration_seconds`

---

## Step by step: 
## Passo 1 — Subir o cluster Kubernetes

```bash
minikube start --driver=docker
kubectl get nodes
```

Criar os namespaces usados no laboratório:

```bash
kubectl create namespace nginx
kubectl create namespace monitoring
```
---

## Passo 2 — Subir o NGINX

Criar os arquivos: `deployment-nginx.yml`, `service-nginx.yml`
Aplicar os manifestos:

```bash
kubectl apply -f deployment-nginx.yml -n nginx
kubectl apply -f service-nginx.yml -n nginx
```

Validar se os pods e os services foram criados com os seguintes comandos:

```bash
kubectl get pods -n nginx
kubectl get svc -n nginx
```

Teste com port-forward para acessar a aplicação rodando dentro do Kubernetes diretamente da sua máquina local: 

```bash
kubectl port-forward svc/nginx-service 8080:80 -n nginx
```

