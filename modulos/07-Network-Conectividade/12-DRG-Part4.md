# Módulo 07 · Aula 12 — Dynamic Routing Gateway - Parte 4

> 📅 Data: 2026-12-22 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
A parte 4 é a revisão do DRG em slides, com uma novidade: os casos de uso. O DRG não serve só para ligar a VCN ao on-premises. Ele simplifica o peering de muitas VCNs, escala até 300 VCNs e permite arquiteturas avançadas como hub-and-spoke, inclusive com um firewall inspecionando o tráfego no meio do caminho.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Definição:** o DRG é um roteador virtual que conecta a rede on-premises às VCNs (e as VCNs entre si).

**Attachments possíveis**
- VCN
- RPC (Remote Peering Connection)
- Túnel IPSec (VPN Site-to-Site)
- Virtual circuit (FastConnect)
- Loopback
- Cross-tenancy (attachments de outra tenancy) 🆕

**Os casos de uso do DRG**

| Caso de uso | O que significa |
|---|---|
| Configuração simplificada | Um único DRG liga várias VCNs (mesma tenancy ou não), sem precisar de vários LPGs |
| Alta disponibilidade | Um FastConnect numa região alcança VCNs em outra região |
| Escala | Até 300 VCNs num único DRG |
| Transit routing | Arquitetura hub-and-spoke |
| Roteamento complexo | Uma route table exclusiva para cada attachment |

**Hub-and-spoke com NVA**

    On-premises ──► DRG ──► VCN hub (com NVA: firewall/inspeção) ──► VCNs spoke

- Hub = a VCN central, por onde todo o tráfego passa
- Spokes = as VCNs das aplicações
- NVA (Network Virtual Appliance) = um firewall virtual na VCN hub, que filtra e inspeciona o tráfego entre o on-premises e os spokes

**Como o motor de roteamento do DRG funciona**
1. O pacote chega ao DRG por algum attachment
2. O DRG consulta a route table associada ao attachment de ENTRADA (ex.: se chegou pela VCN, usa a tabela do VCN attachment)
3. O pacote é encaminhado para o próximo salto definido nessa tabela
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Hub-and-spoke é um padrão que aparece muito em empresas e em entrevistas de cloud, em qualquer provedor. A AWS tem o equivalente com o Transit Gateway, que você vai encontrar na trilha. Se perguntarem "como você centralizaria a segurança de rede de várias aplicações?", a resposta é essa: uma VCN hub com firewall, as aplicações nos spokes, e o DRG fazendo o roteamento entre elas.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Um DRG substitui vários LPGs quando há muitas VCNs para ligar.
- Até 300 VCNs por DRG.
- Hub-and-spoke = transit routing via DRG, e permite usar um NVA na VCN hub para inspecionar o tráfego.
- Uma route table por attachment é possível, e é isso que permite o "roteamento complexo".
- A consulta de rota é feita na tabela do attachment de entrada.
- Se a questão falar em "inspecionar todo o tráfego entre o on-premises e várias VCNs com um firewall central", a resposta é hub-and-spoke com DRG + NVA.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Cite três casos de uso do DRG.
2. Quantas VCNs um DRG suporta?
3. O que é uma arquitetura hub-and-spoke? Qual é o papel do NVA nela?
4. Ao chegar ao DRG, qual route table é consultada para decidir o próximo salto do pacote?
5. Por que usar um DRG em vez de vários LPGs para ligar muitas VCNs na mesma região?
## Referências
- Documentação oficial da OCI: link da página relacionada
