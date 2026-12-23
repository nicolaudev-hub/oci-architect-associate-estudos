# Módulo 07 · Aula 07 — Demo: Remote VCN Peering

> 📅 Data: 2026-12-22 · ⏱️ Duração: 14 min

## Resumo em 3 linhas
A demo conecta a VCN-1 (London, 10.0.0.0/16) à VCN-2 (Chicago, 192.168.0.0/16) com remote peering e faz um ping privado entre as VMs atravessando o Atlântico. Depois, ela mostra um ponto importante: o DRG existe sozinho, e a RPC pode continuar "Peered" mesmo sem a VCN ligada. Nesse caso, o tráfego para.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **1. Criar o DRG e ligá-lo à VCN (nas duas regiões)**
- Networking → Customer Connectivity → Dynamic Routing Gateway → Create → DRG-1 (London)
- DRG-1 → Attachments → Create Virtual Cloud Network Attachment → DRG-1-Attach → VCN-1
- O mesmo em Chicago: DRG-2 ligado à VCN-2
- O attachment aparece tanto na tela da VCN quanto na do DRG

**2. No DRG, tudo é attachment**
Na tela de attachments do DRG aparecem os tipos:
- VCN attachment
- Virtual circuit attachment (FastConnect)
- IPSec tunnel attachment (VPN)
- Remote peering connection attachment

**3. Criar as RPCs (uma em cada DRG)**
- DRG-2 (Chicago) → Remote Peering Connection → Create → 2London
- Abrir a RPC e copiar o OCID dela
- DRG-1 (London) → criar a RPC 2Chicago

**4. Estabelecer a conexão (de um lado só)**
- Na RPC 2Chicago → Establish Connection → região: US Chicago → colar o OCID da RPC 2London
- O status muda para "Peered" primeiro de um lado e, em seguida, do outro

**5. Route rules nos dois lados**
- Chicago: destino 10.0.0.0/24 → Target: DRG
- London: destino 192.168.0.0/24 → Target: DRG

**6. Testar**
- SSH na VM de London (pelo IP público) → ping 192.168.0.2 (o IP privado da VM de Chicago) → ✅

**7. O teste extra: tirar o attachment**
- VCN-1 → excluir o DRG attachment (isso não apaga a VCN nem o DRG, só a ligação entre eles)
- A RPC continua "Peered" nos dois lados
- Ping → ❌ para de funcionar
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O teste do passo 7 é uma lição de troubleshooting que vale para qualquer rede: um status "conectado" numa parte da cadeia não garante que o caminho inteiro funcione. Para o tráfego passar, todos os elos precisam estar certos:

    VM → subnet → route table → VCN attachment → DRG → RPC ══ RPC → DRG → VCN attachment → route table → subnet → VM
    + security rules nos dois lados

Quando algo falhar, percorra a cadeia elo por elo, nos dois sentidos.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- No DRG, tudo é attachment: VCN, virtual circuit (FastConnect), túnel IPSec (VPN) e RPC.
- Para conectar as RPCs, você estabelece a conexão de um lado só, informando a região e o OCID da RPC da outra ponta.
- O DRG é um recurso independente: ele existe e mantém a RPC mesmo sem nenhuma VCN ligada.
- "Peered" não significa tráfego funcionando. Sem o VCN attachment, a VCN não usa o DRG.
- Excluir o DRG attachment não apaga nem a VCN nem o DRG.
- O tráfego passa pelo backbone da OCI, não pela internet.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais tipos de attachment um DRG pode ter?
2. Como se conecta uma RPC à outra? Precisa fazer isso nos dois lados?
3. Uma RPC pode estar "Peered" sem nenhuma VCN ligada ao DRG? O tráfego passa nesse caso?
4. O que é apagado quando você exclui o DRG attachment de uma VCN?
5. Por que a demo usou o IP privado da VM de Chicago no ping?
## Referências
- Documentação oficial da OCI: link da página relacionada
