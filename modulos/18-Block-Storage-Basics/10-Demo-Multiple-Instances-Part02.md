# Módulo 18 · Aula 10 — Demo: attachment em várias instâncias — parte 2

> 📅 Data: 2026-12-30 · ⏱️ Duração: 14 min

## Resumo em 3 linhas
A segunda parte termina o cluster dentro das VMs. Em cada nó: conectar o volume iSCSI, liberar a porta 7777 no firewall do Linux, instalar as ferramentas do OCFS2, configurar o cluster (os nós e os IPs), ajustar o kernel para reiniciar sozinho em caso de falha e montar o volume pelo fstab. O volume é formatado uma única vez, no primeiro nó. No fim, um arquivo criado no node2 aparece no node1: o volume está compartilhado de verdade.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **No node1**

1. Conectar o iSCSI: copiar os comandos de "iSCSI commands" no console → colar na VM → lsblk mostra o disco de 100 GB

2. Firewall do Linux (além do NSG da parte 1):

    sudo firewall-cmd --permanent --add-port=7777/tcp
    sudo firewall-cmd --reload

3. Instalar as ferramentas:

    sudo dnf install -y ocfs2-tools initscripts

4. Configurar o cluster:

    sudo o2cb add-cluster ocfs2cluster
    sudo o2cb add-node ocfs2cluster node01 --ip 10.0.2.11
    sudo o2cb add-node ocfs2cluster node02 --ip <IP-do-node02>
    cat /etc/ocfs2/cluster.conf      # este arquivo precisa ser igual em todos os nós

5. Inicializar o serviço do cluster:

    sudo o2cb.init configure         # iniciar no boot: sim | stack: o2cb | cluster: ocfs2cluster | resto: padrão
    sudo o2cb.init status            # cluster online, drivers carregados
    sudo systemctl enable --now o2cb ocfs2

6. Parâmetros do kernel em /etc/sysctl.conf:

    kernel.panic = 30
    kernel.panic_on_oops = 1

    sudo sysctl -p

- O que fazem: se o kernel encontrar um erro grave, o nó reinicia sozinho depois de 30 segundos, em vez de ficar travado segurando o disco compartilhado (é o fencing da parte 1)

7. Formatar (só uma vez, só no primeiro nó!):

    sudo mkfs.ocfs2 -L ocfs2_vol /dev/sdb

8. Montar:

    sudo mkdir /mnt/shared
    sudo vim /etc/fstab      # linha com o tipo ocfs2 e a opção _netdev
    sudo mount -a
    sudo systemctl daemon-reload

- O _netdev evita problemas no boot quando o disco (que depende da rede, via iSCSI) ainda não está disponível

**No node2**
- Os mesmos passos: iSCSI, firewall, pacotes, cluster.conf, o2cb, sysctl, mount
- ⚠️ Menos a formatação: o volume já tem o sistema de arquivos. Formatar de novo apagaria tudo

**O teste**
- node2: criar /mnt/shared/test.txt com o texto "wrote this connected to node02"
- node1: abrir o mesmo arquivo → o texto escrito no node2 aparece ✅

**As duas camadas de firewall**

| Camada | Onde | Na demo |
|---|---|---|
| Rede da OCI | NSG (ou security list) | NSG ocfs2-cluster, TCP 7777 (parte 1) |
| Sistema operacional | firewalld na VM | firewall-cmd --add-port=7777/tcp |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Essa demo é um ótimo exemplo de troubleshooting de rede em duas camadas: se os nós não se enxergarem, o problema pode estar no NSG (OCI) ou no firewalld (Linux). É um erro clássico liberar a porta só num dos dois e passar horas procurando o problema. No Ubuntu do seu lab, o firewall da VM é o iptables/ufw, mas a lógica é a mesma.

E o cuidado de "formatar só no primeiro nó" vale como regra geral: antes de rodar um mkfs, confira com lsblk -f se o disco já tem um sistema de arquivos. Um mkfs no disco errado apaga os dados na hora.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Volume compartilhado para escrita: sistema de arquivos em cluster (OCFS2) em todos os nós.
- O sistema de arquivos é criado uma única vez.
- O arquivo de configuração do cluster precisa ser igual em todos os nós.
- A porta 7777 precisa ser liberada na OCI (NSG) e no Linux (firewalld).
- Volumes iSCSI no fstab: use _netdev.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que a porta 7777 foi liberada também no firewalld, se já estava liberada no NSG?
2. O que o arquivo /etc/ocfs2/cluster.conf contém, e por que ele precisa ser igual em todos os nós?
3. Para que servem os parâmetros kernel.panic e kernel.panic_on_oops num cluster?
4. Por que o volume não foi formatado de novo no node2?
5. Para que serve a opção _netdev no fstab?
6. Como a demo provou que o volume estava realmente compartilhado?
## Referências
- Documentação oficial da OCI: link da página relacionada
