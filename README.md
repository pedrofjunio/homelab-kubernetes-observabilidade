# Homelab Kubernetes + Observabilidade

Projeto prático de homelab para construir, operar e monitorar um cluster
Kubernetes local, documentando cada etapa: instalação, aplicações,
observabilidade e troubleshooting.

O projeto avança em sincronia com os estudos para a certificação
**CKA (Certified Kubernetes Administrator)**, com foco em prática de terminal,
manifestos YAML versionados e registro dos problemas encontrados e de como
foram resolvidos.

## Ambiente atual

| Item | Configuração |
| --- | --- |
| Virtualização | Oracle VirtualBox |
| VM | `homelab-k8s-01` |
| Sistema | Ubuntu Server 26.04.1 LTS |
| CPU / RAM | 2 vCPU / 4 GB |
| Disco | 30 GB (raiz LVM expandida para 28 GB) |
| Rede | NAT, com DHCP e redirecionamento SSH `127.0.0.1:2222 -> 22` |
| Acesso | SSH a partir do host |
| Snapshot base | `base-limpa-2026-12-18` |

O notebook do laboratório tem 8 GB de RAM, então a estratégia é começar com
um cluster leve de nó único para a prática diária e evoluir depois para
cenários de instalação e administração mais próximos do exame CKA
(kubeadm, upgrade, etcd e nós), usando VMs leves ou laboratório online
quando o hardware local não comportar.

## Roteiro

- [x] VM Ubuntu Server criada, atualizada e acessível por SSH
- [x] Snapshot da base limpa
- [x] Docker e kind instalados na VM
- [x] Primeiro cluster local no ar, com `kubectl` configurado
- [x] Primeira aplicação com Deployment, Service e Ingress
- [ ] Observabilidade: métricas, logs e dashboards
  - [x] metrics-server com `kubectl top` validado
  - [x] Prometheus e Grafana com dashboards do cluster
- [x] Casos de troubleshooting documentados
- [ ] Cenários CKA: kubeadm, upgrade, backup/restore de etcd e manutenção de nós

## Estrutura do repositório

```text
cluster/          Configuração e instalação do cluster
apps/             Aplicações de exemplo (manifestos Kubernetes)
observabilidade/  Monitoramento, métricas, logs e dashboards
troubleshooting/  Problemas encontrados, diagnóstico e solução
docs/             Anotações e decisões do projeto
```

## Princípios

- Tudo que roda no laboratório é documentado com os comandos utilizados.
- Manifestos e configurações ficam versionados neste repositório.
- Nenhum dado de ambiente corporativo é publicado aqui: apenas material do
  laboratório pessoal, com dados fictícios quando necessário.
