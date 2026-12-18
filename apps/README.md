# Aplicações

Manifestos das aplicações que rodam no cluster do homelab.

## nginx (primeira aplicação, 18/12/2026)

Primeira aplicação do cluster, criada no fluxo estilo CKA: o Deployment foi
gerado com `kubectl create deployment --dry-run=client -o yaml` antes de ser
aplicado, e o Service foi exposto com `kubectl expose`.

- Namespace: `homelab`
- Imagem: `nginx:stable`
- Service: ClusterIP na porta 80
- Ingress: controller ingress-nginx, host `homelab.local`
- Validação: rollout concluído, pod `1/1 Running`,
  `curl -I http://127.0.0.1:8080` via `port-forward` respondendo
  `HTTP/1.1 200 OK` (nginx/1.30.9) e, depois do Ingress,
  `curl -I -H "Host: homelab.local" http://127.0.0.1/` também com 200,
  sem `port-forward`. O primeiro curl logo após criar o Ingress retornou
  404 do backend padrão; segundos depois, com a regra propagada, respondeu
  200.

Acesso pelo navegador do Windows, validado em 18/12/2026: regra NAT do
VirtualBox `http` (hospedeiro `127.0.0.1:8080` para convidado
`10.0.2.15:80`), entrada `127.0.0.1 homelab.local` no arquivo `hosts` do
Windows e abertura de `http://homelab.local:8080`, exibindo a página padrão
do nginx.

Manifestos versionados em [`nginx/`](nginx/): `namespace.yaml`,
`deployment.yaml`, `service.yaml` e `ingress.yaml`.

O controller é instalado com o manifesto oficial para kind:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=180s
```

### Recriar

```bash
kubectl apply -f apps/nginx/
kubectl rollout status deployment/nginx -n homelab
curl -I -H "Host: homelab.local" http://127.0.0.1/
```
