# Módulo 11 · Aula 07 — Network Visualizer

> 📅 Data: 2026-12-28 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O Network Visualizer desenha automaticamente o diagrama da rede que está de fato implementada numa região da tenancy: VCNs, subnets, gateways, DRGs, conexões com o on-premises e os recursos dentro de cada subnet. Quanto mais a rede cresce, mais difícil fica entendê-la só pelas telas de configuração, e é aí que ele ajuda. Ele tem três níveis de detalhe: região, VCN e subnet.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O problema que ele resolve:** com várias VCNs, subnets e gateways (como num hub-and-spoke com RPC e conexão on-premises), fica difícil enxergar a arquitetura completa.

**Os três níveis do diagrama**

| Nível | O que mostra |
|---|---|
| Regional topology | A visão geral de toda a rede virtual da região: DRGs, VCNs, CPEs e os diferentes gateways |
| VCN topology | A organização de uma única VCN: as subnets e a configuração de roteamento |
| Subnet topology | O que existe dentro da subnet: instâncias, Load Balancers e serviços como clusters OKE (Kubernetes) |

Você começa pela visão regional e vai "descendo" até a subnet.

**Casos de uso**
- Visualizar e corrigir problemas de configuração de segurança, vendo a relação das security lists e dos NSGs com os outros recursos
- Entender o impacto de uma mudança antes de fazê-la, vendo como os recursos se relacionam
- Ter uma visão melhor dos attachments do DRG, para corrigir problemas de transit routing
 |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O Network Visualizer gera o diagrama "real" da rede, e não o que você acha que configurou. Isso é útil para documentar o seu lab: um print da topologia regional das suas VCNs no README do repositório (ou num post no LinkedIn) mostra a arquitetura de um jeito visual, sem precisar desenhar nada à mão. Só confira antes se o print não expõe IPs públicos ou OCIDs.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O Network Visualizer mostra a topologia implementada, por região e tenancy.
- Três níveis: regional → VCN → subnet.
- Regional = DRGs, VCNs, CPEs e gateways. VCN = subnets e roteamento. Subnet = instâncias, LBs e OKE.
- Ajuda a enxergar a relação das security lists e NSGs com os recursos.
- Ajuda a diagnosticar o transit routing, mostrando os attachments do DRG.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que problema o Network Visualizer resolve?
2. Quais são os três níveis de topologia, e o que cada um mostra?
3. O diagrama mostra a rede planejada ou a rede implementada?
4. Como o Network Visualizer ajuda a diagnosticar problemas de transit routing?
## Referências
- Documentação oficial da OCI: link da página relacionada
