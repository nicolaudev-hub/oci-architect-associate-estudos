# Módulo 07 · Aula 03 — Local VCN Peering - Parte 1

> 📅 Data: 2026-12-22 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
Peering é conectar duas VCNs de forma privada: as instâncias passam a se comunicar pelos IPs privados, sem passar pela internet. O local peering liga VCNs da mesma região, e pode ser feito de duas formas: com LPG (Local Peering Gateway) ou com o DRG atualizado (DRG v2).

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Duas formas de duas VCNs conversarem**

| Opção | Como | IP usado |
|---|---|---|
| Internet pública | Instâncias com IP público, falando pela internet | Público |
| Peering | Acesso privado e direto entre as VCNs | Privado ✅ |

**"Local peering", palavra por palavra**
- Local → as duas VCNs estão na mesma região
- Peering → as duas VCNs são conectadas de forma privada

**LPG e DRG são roteadores virtuais**, da mesma família dos gateways do módulo 5 (IGW, NAT, SGW).

**Limites**

| Recurso | Limite |
|---|---|
| LPGs por VCN | Até 10 |
| DRGs por VCN | 1 (cada VCN se liga a um único DRG) |
| VCNs por DRG | Até 300 attachments |

**As duas formas de fazer local peering**

| | Com LPG | Com DRG atualizado (v2) |
|---|---|---|
| Origem | Forma antiga, de antes do DRG v2 | Forma atual |
| Vantagem | Banda altíssima e latência baixíssima | Flexibilidade de roteamento e escala (até 300 VCNs) |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Hoje as suas VMs conversam entre si pelo Tailscale, que é uma VPN por cima da internet. Se elas estivessem em VCNs da mesma região e você quisesse uma conexão nativa da OCI, a solução seria o local peering, com tráfego privado e sem depender de um agente instalado em cada VM.

Mas lembre do IP Address Insights (aula 6.8): se as suas VCNs usam o mesmo CIDR (provavelmente 10.0.0.0/16), o peering não é possível. Para qualquer VCN nova, escolha um CIDR diferente.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Peering = comunicação por IP privado, sem internet.
- Local peering = mesma região. Remote peering = regiões diferentes.
- Até 10 LPGs por VCN.
- 1 VCN → 1 DRG. 1 DRG → até 300 VCNs.
- LPG → banda alta e latência baixa. DRG v2 → flexibilidade de roteamento.
- Se a questão falar em "conectar muitas VCNs com roteamento centralizado", a resposta tende a ser DRG. Para "duas VCNs, com o máximo de desempenho", LPG.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a vantagem do peering em relação à comunicação pela internet pública?
2. O que significam "local" e "peering" em "local VCN peering"?
3. Quantos LPGs uma VCN pode ter? A quantos DRGs uma VCN pode se ligar? Quantas VCNs um DRG suporta?
4. Quais são as duas formas de fazer local peering? Qual é a vantagem de cada uma?
5. Por que as suas VCNs atuais talvez não pudessem ser pareadas?
## Referências
- Documentação oficial da OCI: link da página relacionada
