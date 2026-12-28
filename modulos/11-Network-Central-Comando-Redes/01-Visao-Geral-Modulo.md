# Módulo 11 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-28 · ⏱️ Duração: 1 min

## Resumo em 3 linhas
O módulo 11 apresenta o Network Command Center, um conjunto de serviços e ferramentas da OCI para diagnosticar e resolver problemas de rede. Cada ferramenta responde a uma pergunta diferente: qual é a latência entre regiões, por onde o tráfego está passando, como a rede está desenhada e o que exatamente está trafegando.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| | Ferramenta | Pergunta que ela responde |
|---|---|
| Inter-Region Latency | Qual é a latência entre as regiões da OCI? |
| Network Path Analyzer | O tráfego consegue ir de A até B? Se não, onde ele para? |
| Network Visualizer | Como está desenhada a minha rede (VCNs, subnets, gateways, conexões)? |
| Virtual Test Access Points (VTAP) | Quais pacotes estão realmente passando por um recurso? (espelhamento de tráfego) |
| Capture Filters | Quais desses pacotes eu quero capturar? (o filtro usado pelo VTAP) |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o que já vi
- O Network Path Analyzer automatiza o troubleshooting "elo por elo" que fizemos à mão nos módulos 5 e 7: route tables, security lists, NSGs, gateways e DRG.
- O Network Visualizer ajuda a enxergar arquiteturas como o hub-and-spoke do transit routing (aula 7.26).
- A latência entre regiões importa para cenários como o remote peering (aula 7.6) e o failover por DNS entre Phoenix e Osaka (aula 10.13).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->

## Referências
- Documentação oficial da OCI: link da página relacionada
