# metrics-server

Primeiro componente de observabilidade do homelab, instalado em 19/12/2026
no cluster kind `homelab` (Kubernetes v1.37.0).

## Por que ele primeiro

O metrics-server é leve (cabe folgado na VM de 3 GB), alimenta o
`kubectl top` e o HPA, e é o tipo de componente que a CKA cobra saber
diagnosticar. Dashboards e histórico vêm depois, com o consumo real do
cluster já visível.

## Instalação

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.1/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deployment/metrics-server --timeout=120s
```

A versão v0.9.1 é compatível com Kubernetes 1.34+ e foi testada em kind
v0.33.0 com nó v1.37.0, exatamente o ambiente do homelab.

## Por que o patch

No kind, o certificado do kubelet não é assinado pela CA que o
metrics-server espera. Sem o `--kubelet-insecure-tls`, o pod sobe mas nunca
fica Ready e o log mostra erro `x509`. É um ajuste só de laboratório: em
cluster de produção, o certo é corrigir os certificados do kubelet, nunca
desligar a verificação.

## Validação

```bash
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top nodes
kubectl top pods -A
```

Resultado em 19/12/2026, minutos após a instalação:

- `v1beta1.metrics.k8s.io` com `AVAILABLE: True`.
- Nó `homelab-control-plane`: 1165m de CPU (58%) e 1350Mi de memória
  (51%), ainda com o pico de subida do cluster.
- Pod do nginx: 0m de CPU e 18Mi de memória.
- O próprio metrics-server: 17m de CPU e 15Mi de memória.

Se o `kubectl top` responder `Metrics API not available` logo no começo,
esperar 30 segundos e repetir antes de mexer em qualquer coisa: é a
primeira coleta. Se persistir, coletar:

```bash
kubectl -n kube-system get pods -l k8s-app=metrics-server
kubectl -n kube-system logs deployment/metrics-server --tail=30
```
