# Prometheus e Grafana

Histórico de métricas e dashboards do cluster, com a pilha
`kube-prometheus-stack` instalada via Helm em versão enxuta para caber
na VM do laboratório.

## Ambiente

- VM `homelab-k8s-01`: 2 vCPU, 4 GB de RAM (ampliada de 3 GB durante
  esta etapa), Ubuntu Server 26.04.1
- Cluster kind `homelab`, Kubernetes v1.37.0, nó único
- Helm v3.22.2
- Chart `prometheus-community/kube-prometheus-stack` 96.8.2
  (app v0.96.0), release `monitoring`, namespace `monitoring`

## Instalação

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --version 96.8.2 \
  -f ~/monitoring-values.yaml \
  --wait --timeout 10m
```

O arquivo de valores local (`~/monitoring-values.yaml`, fora do
repositório porque contém a senha do Grafana) usa a configuração
enxuta abaixo. A senha fica só no arquivo local, nunca versionada.

```yaml
alertmanager:
  enabled: false

prometheusOperator:
  resources:
    requests: { cpu: 50m, memory: 64Mi }
    limits: { memory: 128Mi }

prometheus:
  ingress:
    enabled: true
    ingressClassName: nginx
    hosts: [prometheus.local]
  prometheusSpec:
    retention: 2d
    retentionSize: 1GB
    resources:
      requests: { cpu: 100m, memory: 256Mi }
      limits: { memory: 512Mi }

grafana:
  adminPassword: <definida no arquivo local>
  persistence:
    enabled: false
  ingress:
    enabled: true
    ingressClassName: nginx
    hosts: [grafana.local]
  resources:
    requests: { cpu: 250m, memory: 256Mi }
    limits: { memory: 512Mi }

kubeStateMetrics:
  resources:
    requests: { cpu: 25m, memory: 64Mi }
    limits: { memory: 128Mi }

nodeExporter:
  resources:
    requests: { cpu: 25m, memory: 32Mi }
    limits: { memory: 64Mi }
```

Decisões da configuração enxuta:

- Sem Alertmanager por enquanto (alertas são uma etapa posterior).
- Retenção curta do Prometheus: 2 dias, teto de 1 GB.
- Sem persistência no Grafana: dashboards vêm do provisionamento do
  chart; o histórico se perde ao recriar o pod, aceitável no lab.
- Requests/limits apertados em todos os componentes.

## Ajustes necessários nesta VM

A primeira instalação falhou e o Grafana só estabilizou depois de
ajustes aplicados direto no Deployment `monitoring-grafana`. O caso
completo está em
[troubleshooting/02](../troubleshooting/02-prometheus-grafana-vm-pequena.md).
Resumo do estado final do container `grafana`:

- Sem liveness probe (a subida lenta era morta pela probe); readiness
  com `initialDelaySeconds: 30` e `failureThreshold: 60`.
- `GF_PLUGINS_PREINSTALL_DISABLED=true` e checagem de atualizações
  desligada (`GF_ANALYTICS_CHECK_FOR_UPDATES=false`,
  `GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES=false`): a pré-instalação de
  plugins em segundo plano disputava CPU com as migrações internas.
- `GF_DATABASE_WAL=true`, `GF_DATABASE_QUERY_RETRIES=10` e
  `GF_DATABASE_TRANSACTION_RETRIES=20`: o banco interno é SQLite e o
  provisionamento falhava com `database is locked (SQLITE_BUSY)`.
- Resources do Grafana ampliados para request de 250m/256Mi e limit
  de 512Mi (o limit original de 256Mi era apertado demais).

> Atenção: esses ajustes foram aplicados com `kubectl patch` no
> Deployment e depois registrados no arquivo de valores local
> (`grafana.deploymentStrategy`, `grafana.livenessProbe: null`,
> `grafana.readinessProbe`, `grafana.env` e `grafana.resources`),
> validados com `helm template` em 20/12/2026: o render mostra as
> variáveis GF, a readiness com `failureThreshold: 60`, o
> `maxUnavailable: 1` e nenhuma liveness probe no container do
> Grafana. Detalhe: `livenessProbe: {}` não remove a probe, porque o
> Helm mescla com o padrão do subchart; `null` remove. A release
> também ficou marcada como `failed` no Helm (a falha foi na criação
> dos CRDs, mas os workloads subiram); reconciliar a release é um
> passo consciente, sem derrubar a pilha que está funcionando.

## Validação

```bash
kubectl -n monitoring get pods
curl -I -H "Host: grafana.local" http://127.0.0.1/
curl -I -H "Host: prometheus.local" http://127.0.0.1/
kubectl top nodes
```

Resultado em 20/12/2026:

- Todos os pods `Running`: Grafana `3/3`, Prometheus `2/2`, operator,
  kube-state-metrics e node-exporter `1/1`.
- Grafana respondeu `302` para `/login`; Prometheus respondeu `405`
  ao HEAD (ele não aceita esse método, mas está vivo).
- Nó em 733m de CPU (36%) e 2024Mi de memória (59%).
- Acesso pelo navegador do Windows em `http://grafana.local:8080`
  (entrada `127.0.0.1 grafana.local` no `hosts` do Windows e a regra
  NAT `127.0.0.1:8080 -> VM:80` que já existia), com o Grafana
  enxergando o cluster via Prometheus: 1 cluster, 21 pods.
