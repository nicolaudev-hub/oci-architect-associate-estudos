# Módulo 11 · Aula 08 — Demo: Network Visualizer

> 📅 Data: 2026-12-28 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A demo navega pelo Network Visualizer numa rede com 3 VCNs (uma funcionando como hub), um DRG com remote peering para duas regiões e um FastConnect. Ela mostra como ler os ícones, como ver os detalhes de cada recurso, como alternar entre o mapa de roteamento e o mapa de segurança, e como baixar o diagrama.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Onde fica:** Networking → Network Command Center → Network Visualizer. Ele já carrega os recursos da região e do compartment selecionados.

**2. Outras regiões:** os recursos de Melbourne e Toronto não aparecem em detalhe, só como regiões ligadas a Sydney. Para ver o que existe lá, abra o Visualizer naquela região.

**3. A legenda**

| Ícone | Representa |
|---|---|
| Círculo grande | Uma região da OCI, com o código de 3 letras do aeroporto (ex.: SYD) |
| Hexágono | Uma VCN |
| Círculos coloridos | Gateways (IGW, NAT, SGW, LPG...) |
| Linhas do DRG | Os attachments: VCNs, RPCs e o virtual circuit |

**4. O que aparece na rede da demo**
- 3 VCNs, com a do centro tendo 2 LPGs (formato hub)
- IGW, NAT Gateway e Service Gateway
- Um DRG com 5 attachments: 2 VCNs, 2 RPCs (para Melbourne e Toronto) e 1 virtual circuit
- Um FastConnect com o Megaport, no estado "down", esperando o provedor

**5. Detalhes ao clicar num recurso**
- NAT Gateway → o IP público dele e a route table associada
- DRG → nome, compartment, OCID e a lista de attachments, numa tela parecida com a do console

**6. Dois modos de visão**

| Modo | O que mostra |
|---|---|
| Routing | As rotas de cada subnet. Ex.: a subnet pública tem 0.0.0.0/0 → IGW, rotas mais específicas para os LPGs e uma rota para o DRG. Um "+2" agrupa rotas extras para o mesmo destino |
| Security | As security lists de cada subnet (a padrão vale para a subnet pública, e a privada tem a sua própria) |

**7. Child compartments:** uma caixa de seleção inclui os recursos dos compartments filhos no mapa.

**8. Baixar o diagrama**
- Uma imagem em alta resolução, boa para apresentações
- Uma versão em baixa resolução, mas com os dados de cada recurso: status das RPCs, OCIDs, nomes de domínio das VCNs e o IP do NAT Gateway
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
⚠️ Cuidado ao usar o download no portfólio: a versão com dados inclui OCIDs e IPs, o que contraria a sua regra de não publicar esses dados no repositório. Para o README ou o LinkedIn, use só a imagem, e confira se nenhum IP público aparece nela.

Essa demo também é uma boa revisão visual dos módulos 5 e 7: dá para ver numa tela só o hub com LPGs, o DRG com os attachments e as rotas mais específicas vencendo o 0.0.0.0/0.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Caminho: Networking → Network Command Center → Network Visualizer.
- O mapa é por região e compartment, com a opção de incluir os child compartments.
- As outras regiões aparecem só como conexões. Os detalhes ficam no Visualizer de cada região.
- Dois modos: roteamento e segurança.
- Clicar num recurso mostra os detalhes (IPs, OCIDs, route tables, attachments).
- Dá para baixar o mapa como imagem de alta resolução ou como arquivo com os dados dos recursos.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que os recursos de Melbourne e Toronto não aparecem em detalhe no mapa de Sydney?
2. O que representam o círculo grande, o hexágono e os círculos coloridos?
3. Quais são os dois modos de visão, e o que cada um mostra?
4. Quantos attachments o DRG da demo tinha, e de quais tipos?
5. Que cuidado você precisa ter ao publicar o diagrama baixado?
## Referências
- Documentação oficial da OCI: link da página relacionada
