# Observabilidade

Monitoramento do homelab: métricas, logs, alertas e dashboards.

A pilha é montada por etapas, respeitando os limites de hardware do
laboratório (VM com 4 GB de RAM), e cada ferramenta tem sua configuração
versionada nesta pasta.

## Etapas

- [x] metrics-server: métricas de CPU/memória de nós e pods
      ([metrics-server.md](metrics-server.md))
- [x] Dashboards e histórico de métricas com Prometheus e Grafana
      ([prometheus-grafana.md](prometheus-grafana.md))
- [ ] Logs centralizados
- [ ] Alertas
