# Módulo 07 · Aula 05 — Demo: Local VCN Peering

> 📅 Data: 2026-12-22 · ⏱️ Duração: 13 min

## Resumo em 3 linhas
A demo monta o local peering das duas formas, em duas regiões diferentes (London com LPG e Chicago com DRG), usando o mesmo cenário: VCN-1 (10.0.0.0/16) e VCN-2 (192.168.0.0/16). O teste é um ping entre as VMs pelo IP privado, que só funciona depois de caminho + rota + permissão, e responde em menos de 1 ms. No fim, o instrutor responde "qual é melhor?": depende.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Preparação (já feita antes)**
- As duas VCNs criadas pelo wizard (já vêm com IGW, NAT e SGW, mas sem LPG)
- Security list das duas liberando ICMP (para o ping funcionar)
- Uma VM em cada VCN
- Ping de VM-1 para VM-2 → ❌ falha (ainda não há caminho nem rota)

**Forma 1: LPG (região London)**
1. VCN-1 → Gateways → Create Local Peering Gateway → LPG-1
2. Route table da VCN-1 → Add Route Rule → Target type: Local Peering Gateway → Destino: 192.168.0.0/24 (a subnet pública da VCN-2) → Target: LPG-1
3. VCN-2 → criar o LPG-2
4. No LPG-2 → menu ⋮ → Establish Peering Connection → escolher a VCN-1 e o LPG-1 (ou colar o OCID do LPG da outra ponta)
5. Route table da VCN-2 → Destino: 10.0.0.0/24 → Target: LPG-2
6. Status do LPG: "Peered – Connected"
7. Ping → ✅ menos de 1 ms

**Forma 2: DRG (região Chicago)**
1. Networking → Customer Connectivity → Dynamic Routing Gateway → Create → DRG
2. DRG → Attachments → Create VCN Attachment → VCN-1
3. Mesmo caminho → attachment da VCN-2. Repare que a VCN-1 não aparece mais na lista, porque já está ligada (1 VCN → 1 DRG).
4. Route table da VCN-1 → Target type: Dynamic Routing Gateway → Destino: 192.168.0.0/24 → DRG
5. Route table da VCN-2 → Destino: 10.0.0.0/24 → DRG
6. Ping → ✅ menos de 1 ms

## ⚠️ Pontos de atenção (cara de prova)
- A conexão entre os LPGs é estabelecida de um lado só: em um dos LPGs você aponta para o outro. Os dois LPGs precisam existir antes.
- O LPG da outra ponta pode ser escolhido na lista ou informado pelo OCID. O OCID é o que permite parear com uma VCN de outra tenancy. Na demo, as duas estavam na mesma tenancy.
- O destino da rota pode ser a VCN inteira (/16) ou só uma subnet (/24). A demo liberou só a subnet pública, o que é mais restrito.
- DRG fica em Networking → Customer Connectivity.
- Uma VCN só pode ter um attachment de DRG, por isso ela some da lista depois de ligada.
- O ping só funcionou porque o ICMP já estava liberado na security list. Caminho + rota + permissão, de novo.
- Qual é melhor? Para ligar só duas VCNs na mesma região e tenancy, o LPG tem um pouco menos de latência, porque o DRG adiciona camadas de roteamento internas. O DRG vale a pena quando você precisa de flexibilidade e escala (muitas VCNs, on-premises, outras regiões).
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Essa demo usa exatamente o que você já faz no lab (route tables, security list, ping para testar), só que com um gateway novo. Para praticar, ela é barata: VCNs, LPGs e DRG não têm custo, só as VMs, que podem ser Always Free.

Detalhe útil: as duas VCNs tinham CIDRs diferentes (10.0.0.0/16 e 192.168.0.0/16). Se você criar VCNs pelo wizard para testar, troque o CIDR sugerido em uma delas, senão o peering não funciona.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A conexão entre os LPGs é estabelecida de um lado só: em um dos LPGs você aponta para o outro. Os dois LPGs precisam existir antes.
- O LPG da outra ponta pode ser escolhido na lista ou informado pelo OCID. O OCID é o que permite parear com uma VCN de outra tenancy. Na demo, as duas estavam na mesma tenancy.
- O destino da rota pode ser a VCN inteira (/16) ou só uma subnet (/24). A demo liberou só a subnet pública, o que é mais restrito.
- DRG fica em Networking → Customer Connectivity.
- Uma VCN só pode ter um attachment de DRG, por isso ela some da lista depois de ligada.
- O ping só funcionou porque o ICMP já estava liberado na security list. Caminho + rota + permissão, de novo.
- Qual é melhor? Para ligar só duas VCNs na mesma região e tenancy, o LPG tem um pouco menos de latência, porque o DRG adiciona camadas de roteamento internas. O DRG vale a pena quando você precisa de flexibilidade e escala (muitas VCNs, on-premises, outras regiões).


## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que o primeiro ping falhou, mesmo com as duas VMs na mesma região?
2. Para conectar dois LPGs, é preciso configurar a conexão nos dois lados?
3. Como parear um LPG com uma VCN de outra tenancy?
4. Por que a VCN-1 não aparecia na lista ao criar o segundo attachment do DRG?
5. Para ligar só duas VCNs na mesma região, LPG ou DRG? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada
