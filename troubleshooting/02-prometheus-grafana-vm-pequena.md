# 02 - Prometheus/Grafana em VM pequena: CRDs, probe e SQLite

## Sintoma

A primeira instalação do `kube-prometheus-stack` (chart 96.8.2, valores
enxutos) na VM de 2 vCPU / 3 GB falhou:

```text
Error: INSTALLATION FAILED: failed to install CRD crds/crd-alertmanagerconfigs.yaml
... read: connection reset by peer
```

O diagnóstico logo depois mostrou o control plane sofrendo sob carga:
apiserver `0/1` com restarts, scheduler em `CrashLoopBackOff`,
controller-manager e metrics-server reiniciando, VM com 1,0 GiB
disponível e swap em uso. A release `monitoring` ficou `failed`, mas
os 10 CRDs `monitoring.coreos.com` tinham entrado.

## O que aconteceu depois

Com o notebook e a VM ligados durante a noite, os workloads subiram
sozinhos apesar da release `failed`: Prometheus `2/2`, operator,
kube-state-metrics e node-exporter `1/1`. Só o Grafana ficou em
`CrashLoopBackOff` (`2/3`, 29 restarts), morto pela liveness probe
com `connection refused` na porta 3000, sem `OOMKilled` nos eventos.

Lições dessa fase:

- Release `failed` no Helm não significa que nada subiu. Antes de
  desinstalar ou reinstalar, olhar os pods: desinstalar jogaria fora
  a pilha que já estava de pé.
- Não repetir o `helm install` idêntico: os CRDs já estavam criados e
  foram a parte pesada que derrubou o apiserver.

## Diagnóstico do Grafana

1. A VM foi ampliada de 3072 para 4096 MB e reiniciada. O control
   plane estabilizou, mas o Grafana continuou caindo: não era só
   memória da VM.
2. O log do container (`logs -c grafana --previous`) mostrou as
   migrações internas do banco levando mais de 1 minuto nos 2 vCPU.
   A liveness probe matava o container antes de a porta 3000 abrir.
3. Aumentar o `initialDelaySeconds` para 180s não bastou, e com
   `maxUnavailable` padrão o pod velho e o novo disputavam CPU.
   Mesmo com 600s de atraso o Grafana reiniciou: a subida, com
   migrações e pré-instalação de plugins em segundo plano usando
   mais de 1100m de CPU, passava de 10 minutos.
4. Removida a liveness probe e desligada a pré-instalação de plugins
   (`GF_PLUGINS_PREINSTALL_DISABLED=true`), o container ainda saiu
   uma vez com `Error`, exit 1. O log da instância anterior mostrou
   a causa raiz:

   ```text
   Datasource provisioning error: database is locked (5) (SQLITE_BUSY)
   ```

   O banco interno do Grafana é SQLite, que aceita um escritor por
   vez. Na VM lenta, migrações e provisionamento disputavam o banco
   até o Grafana desistir. O container usava 233Mi, colado no limit
   de 256Mi dos valores originais.

## Solução

Patches aplicados no Deployment `monitoring-grafana`:

- Liveness probe removida; readiness com `initialDelaySeconds: 30` e
  `failureThreshold: 60` (ele só recebe tráfego quando está pronto).
- `GF_PLUGINS_PREINSTALL_DISABLED=true`,
  `GF_ANALYTICS_CHECK_FOR_UPDATES=false` e
  `GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES=false`.
- `GF_DATABASE_WAL=true`, `GF_DATABASE_QUERY_RETRIES=10` e
  `GF_DATABASE_TRANSACTION_RETRIES=20` para o SQLite tolerar a
  contenção de escrita.
- Resources do Grafana: request 250m/256Mi, limit 512Mi.
- VM ampliada para 4096 MB.

Resultado: Grafana `3/3 Running`, 0 restarts, pronto em 82 segundos.
Ingress validado (Grafana `302` para `/login`, Prometheus vivo) e
login pelo navegador do Windows em `grafana.local:8080`, enxergando
o cluster via Prometheus.

## Pendências conscientes

- Os patches foram manuais (`kubectl patch`) e depois registrados no
  arquivo de valores local, validados com `helm template`:
  `grafana.livenessProbe: null` remove a probe do render (`{}` não
  remove, porque o Helm mescla com o padrão do subchart), junto de
  readiness, variáveis GF, resources e `maxUnavailable: 1`.
- A release continua `failed` no Helm. Reconciliar (upgrade ou
  limpeza) é um passo planejado, não emergencial, porque a pilha
  está funcionando.

## Aprendizados

- Em hardware pequeno, o padrão de produção do chart não cabe sem
  ajuste: probes, limits e tarefas de fundo precisam ser revistos.
- `CrashLoopBackOff` nem sempre é erro da aplicação: aqui foi probe
  impaciente primeiro e contenção de SQLite depois. O log do
  container certo (`-c grafana`, não o sidecar) e o `lastState`
  (`Error` exit 1, não `OOMKilled`) separaram as causas.
- Medir antes de mexer: `kubectl top` por container mostrou o
  Grafana usando mais da metade da CPU da VM durante a subida.
