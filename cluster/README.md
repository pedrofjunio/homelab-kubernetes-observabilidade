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
- Acesso a partir do Windows: regras NAT do VirtualBox `ssh`
  (`127.0.0.1:2222` para `10.0.2.15:22`) e `http` (`127.0.0.1:8080` para
  `10.0.2.15:80`), com `127.0.0.1 homelab.local` no `hosts` do Windows.
- Snapshots da VM: `base-limpa-2026-12-18` (base sem cluster) e
  `cluster-homelab-2026-12-18` (cluster pronto, validado após reboot).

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
