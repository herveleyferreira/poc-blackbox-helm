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
<img width="1306" height="386" alt="nginx" src="https://github.com/user-attachments/assets/8497ec81-5d3d-48a7-ab1c-9ddac053de81" />

---

## Passo 3 — Instalar o Prometheus com Helm

Adicionar o repositório:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Validar instalação:

```bash
helm list -n monitoring
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

Abrir a UI do Prometheus:

```bash
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090 -n monitoring
```

<img width="1306" height="527" alt="image" src="https://github.com/user-attachments/assets/e824832a-c31a-4602-b305-185034869d62" />

## Passo 4 — Instalar o Blackbox Exporter com Helm

Criar o arquivo `blackbox-values.yml`
Instalar o chart:

```bash
helm upgrade --install blackbox oci://ghcr.io/prometheus-community/charts/prometheus-blackbox-exporter -n monitoring -f blackbox-values.yml
```

Validar com os seguintes comandos:

```bash
helm list -n monitoring
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get servicemonitor -n monitoring
```

---

## Passo 5 — Testar os probes no terminal

### Abrir o Blackbox Exporter localmente

```bash
kubectl port-forward svc/blackbox-prometheus-blackbox-exporter 9115:9115 -n monitoring
```
<img width="800" height="255" alt="blackbox" src="https://github.com/user-attachments/assets/264fcc6e-278a-46c4-ae3a-ebc747a2a0f5" />

### Probe HTTP

```bash
curl -s "http://localhost:9115/probe?target=http://nginx-service.nginx.svc.cluster.local&module=http_2xx" | grep probe_success
```

Resultado esperado:

<img width="1295" height="119" alt="http_2xx" src="https://github.com/user-attachments/assets/bf75f9cf-7ff4-42dc-991e-a8dbab39248c" />

### Probe TCP

```bash
curl -s "http://localhost:9115/probe?target=nginx-service.nginx.svc.cluster.local:80&module=tcp_connect" | grep probe_success
```

Resultado esperado:

<img width="1299" height="115" alt="tcp_connect" src="https://github.com/user-attachments/assets/9c0bcbec-ab82-4ea7-b5e0-7df029540d25" />

### Probe DNS

```bash
curl -s "http://localhost:9115/probe?target=kube-dns.kube-system.svc.cluster.local:53&module=dns_nginx" | grep probe_success
```

Resultado esperado:

<img width="1300" height="112" alt="dns" src="https://github.com/user-attachments/assets/b3f03745-f465-4064-9b39-91adae0c81dc" />

---

## Passo 6 — Validar no Prometheus

Na UI do Prometheus, consulte:

```text
probe_success
```

Resultado esperado: 

<img width="1306" height="527" alt="prometheusui" src="https://github.com/user-attachments/assets/944f946b-8e5f-41dd-a30f-d8cd79e2c822" />

## Referências oficiais

### Kubernetes

- Services: https://kubernetes.io/docs/concepts/services-networking/service/
- DNS for Services and Pods: https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- Security Context: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/
- Resource Management for Pods and Containers: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/

### Helm

- Helm charts: https://helm.sh/docs/topics/charts/
- Helm install: https://helm.sh/docs/helm/helm_install/
- Helm upgrade: https://helm.sh/docs/helm/helm_upgrade/

### Prometheus Community Charts

- kube-prometheus-stack: https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/README.md
- prometheus-blackbox-exporter: https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus-blackbox-exporter
