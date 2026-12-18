# Aplicações

Manifestos das aplicações que rodam no cluster do homelab.

## nginx (primeira aplicação, 18/12/2026)

Primeira aplicação do cluster, criada no fluxo estilo CKA: o Deployment foi
gerado com `kubectl create deployment --dry-run=client -o yaml` antes de ser
aplicado, e o Service foi exposto com `kubectl expose`.

- Namespace: `homelab`
- Imagem: `nginx:stable`
- Service: ClusterIP na porta 80
- Validação: rollout concluído, pod `1/1 Running` e
  `curl -I http://127.0.0.1:8080` via `port-forward` respondendo
  `HTTP/1.1 200 OK` (nginx/1.30.9)

Manifestos versionados em [`nginx/`](nginx/): `namespace.yaml`,
`deployment.yaml` e `service.yaml`.

### Recriar

```bash
kubectl apply -f apps/nginx/
kubectl rollout status deployment/nginx -n homelab
kubectl port-forward -n homelab svc/nginx 8080:80
curl -I http://127.0.0.1:8080
```
