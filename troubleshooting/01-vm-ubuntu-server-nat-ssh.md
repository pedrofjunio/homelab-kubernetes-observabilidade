# 01 - VM Ubuntu Server sem IPv4: Bridge, netplan e NAT

## Contexto

Criação da VM `homelab-k8s-01` no VirtualBox para o homelab Kubernetes,
em um notebook com 8 GB de RAM.

## Problemas encontrados

### 1. ISO Desktop não carregava

Depois de dias de tentativas com a ISO do Ubuntu Desktop, a troca para o
**Ubuntu Server** resolveu: instalação mais leve, sem interface gráfica e
consumo de memória bem menor, ideal para o laboratório.

### 2. VM sem IPv4 em modo Bridge

A VM subiu com hostname e usuário corretos, mas a interface `enp0s3` tinha
apenas IPv6 link-local, sem IPv4. Em modo Bridge sobre Wi-Fi corporativo, a
rede reconhece o notebook, mas não entrega DHCP para o MAC novo da VM.

Diagnóstico dentro da VM:

```bash
ip a
ip route
cat /etc/netplan/00-installer-config.yaml
```

A rota estava vazia e o arquivo do netplan não tinha `dhcp4: true`, ou
seja, mesmo após trocar o adaptador para **NAT**, o sistema não pedia
endereço IPv4 via DHCP.

### 3. Correção do netplan

Editar o YAML na mão falhou silenciosamente (o arquivo não salvou). A
correção confiável foi usar o próprio netplan:

```bash
sudo netplan set ethernets.enp0s3.dhcp4=true
sudo netplan apply
ip a
```

Resultado: `inet 10.0.2.15/24` na `enp0s3`, com a rota padrão pelo gateway
NAT do VirtualBox. O endereço voltou automaticamente após reboot,
confirmando que a configuração persistiu.

### 4. SSH recusado a partir do host

Com a rede funcionando, o teste a partir do Windows:

```powershell
ssh -p 2222 pedro@127.0.0.1
```

retornou `Connection refused`, porque a regra de redirecionamento de portas
do NAT ainda não existia. Dentro da VM, a porta 22 já estava escutando
(`ss -tln | grep 22`), mesmo com `systemctl is-active ssh` mostrando
`inactive`: o Ubuntu usa ativação por socket, e o serviço só sobe quando
alguém conecta.

Solução: no VirtualBox, em **Configurações > Rede > Adaptador 1 (NAT) >
Avançado > Redirecionamento de Portas**, criar a regra:

| Campo | Valor |
| --- | --- |
| Nome | `ssh` |
| Protocolo | TCP |
| IP do hospedeiro | `127.0.0.1` |
| Porta do hospedeiro | `2222` |
| IP do convidado | `10.0.2.15` |
| Porta do convidado | `22` |

Após isso, o SSH conectou normalmente.

### 5. Disco raiz menor que o disco virtual

O disco virtual era de 30 GB, mas a raiz tinha só 14 GB. O `sudo vgs`
mostrou 14 GB livres no volume group `ubuntu-vg`. Expansão online, sem
desligar a VM:

```bash
sudo lvextend -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
df -h /
```

Raiz expandida para 28 GB.

## Resultado

VM atualizada (`apt update`/`upgrade`, kernel novo carregado após reboot),
rede NAT com DHCP persistente, SSH acessível pelo host e snapshot da base
limpa criado com a VM desligada: `base-limpa-2026-12-18`.

## Lições

- Em rede corporativa, Bridge pode não entregar IP para a VM; NAT com
  redirecionamento de portas é o caminho previsível para laboratório.
- `ip route` vazio + netplan sem `dhcp4` explicam "sem internet" melhor do
  que qualquer chute: diagnosticar antes de reinstalar.
- Serviço `inactive` nem sempre é problema: confira quem está escutando na
  porta com `ss`.
- Snapshot da base limpa logo após validar rede e SSH economiza horas
  quando algo quebra depois.
