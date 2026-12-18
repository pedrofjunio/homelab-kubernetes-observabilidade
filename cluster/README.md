# Cluster

Configuração e instalação do cluster Kubernetes do homelab.

## Estado atual (18/12/2026)

- VM `homelab-k8s-01`: Ubuntu Server 26.04.1 LTS, 2 vCPU, 3 GB de RAM,
  snapshot base `base-limpa-2026-12-18`.
- Docker Engine 29.10.2, instalado pelo repositório oficial da Docker.
- kind v0.33.0 e kubectl v1.38.0.
- Cluster `homelab` criado com a configuração em
  [`kind-config.yaml`](kind-config.yaml): um nó control-plane
  (`homelab-control-plane`), Kubernetes v1.37.0, status `Ready`,
  label `ingress-ready=true` e portas 80/443 mapeadas para a VM.
- Controller ingress-nginx instalado e validado com a aplicação nginx
  respondendo pelo host `homelab.local` na porta 80 da VM.

## Recriar o cluster

```bash
kind create cluster --name homelab --config kind-config.yaml --wait 180s
kubectl get nodes -o wide
kubectl get pods -A
```

## Apagar o cluster

```bash
kind delete cluster --name homelab
```

Apagar o cluster não afeta a VM nem o snapshot da base limpa.
