# Módulo 07 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-22 · ⏱️ Duração: 2 min

## Resumo em 3 linhas
O módulo 5 ensinou o que existe dentro de uma VCN. Agora a pergunta é: como conectar a VCN a outras redes? O módulo cobre o peering entre VCNs (local e remoto) e a conexão com a rede on-premises (VPN Site-to-Site e FastConnect), com um mergulho profundo no DRG, que é a peça comum a essas conexões.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  | Cenário | Solução |
|---|---|
| VCN ↔ VCN na mesma região | Local Peering |
| VCN ↔ VCN em regiões diferentes | Remote Peering |
| VCN ↔ rede on-premises (data center) | VPN Site-to-Site ou FastConnect |

- Tanto a VPN Site-to-Site quanto o FastConnect precisam de um DRG (Dynamic Routing Gateway).  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
- LPG e DRG já apareceram como targets de route table (aula 5.10).
- CIDRs sobrepostos impedem o peering (Skill Check do módulo 5 e IP Address Insights).
- BGP e ASN (31898 da Oracle) já apareceram na aula 6.7, e voltam com o FastConnect.
- O wizard com VPN site-to-site (aula 5.8) já criava um DRG ligado ao CPE.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- VPN e FastConnect → sempre passam pelo DRG.
- Local = mesma região. Remote = regiões diferentes.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a diferença entre local peering e remote peering?
Quais são as duas opções para conectar a VCN à rede on-premises?
Qual componente é obrigatório tanto na VPN Site-to-Site quanto no FastConnect?
## Referências
- Documentação oficial da OCI: link da página relacionada
