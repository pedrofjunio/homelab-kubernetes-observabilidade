# Docs

Anotações, decisões de arquitetura e referências do projeto.

## Decisões até aqui

- **Ubuntu Server em vez de Desktop**: mais leve para o notebook de 8 GB e
  suficiente para um nó de laboratório acessado por SSH.
- **NAT em vez de Bridge**: Bridge não recebeu DHCP na rede utilizada;
  NAT com redirecionamento `127.0.0.1:2222 -> 22` dá acesso SSH previsível
  sem depender da rede local.
- **Cluster leve primeiro**: começar com kind em nó único para a prática
  diária de `kubectl` e manifestos; cenários de kubeadm/HA/upgrade virão
  depois, com VMs leves ou laboratório online.
- **Snapshot antes de instalar qualquer coisa**: a base limpa
  (`base-limpa-2026-12-18`) permite voltar atrás em minutos.
