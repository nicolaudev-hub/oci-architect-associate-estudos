# Módulo 06 · Aula 8 — Demo IP Address Insights

> 📅 Data: 2026-12-22 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
O IP Address Insights é um painel que mostra todos os IPs de todas as VCNs da região num só lugar. Ele avisa sobre CIDRs sobrepostos, mostra o quanto cada subnet está ocupada e relaciona os IPs privados aos públicos. É a ferramenta para "enxergar" o plano de endereçamento da tenancy inteira.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  O que a ferramenta mostra

Caminho: Networking → IP Management → IP Address Insights → escolher os compartments no filtro

1. Aviso de sobreposição (overlap) 🟠

Na demo: 11 VCNs com o mesmo CIDR 10.0.0.0/16
Isso não significa que elas estão conectadas. Significa que não dá para conectá-las por peering (é a questão 5 do Skill Check do módulo 5 aparecendo ao vivo!).
Causa provável: o VCN Wizard, que sugere 10.0.0.0/16 por padrão, e ninguém mudou.

2. Detalhes de cada VCN: VCNs com IPv6, VCNs com mais de um CIDR (ex.: 10.0.0.0/16 + 192.168.0.0/24) e, ao expandir, as subnets e os recursos dentro delas

3. Ocupação (%)

Uma subnet /30 com um recurso só aparece com 100% de uso. Por quê?
/30 = 2^(32−30) = 4 IPs
− 3 reservados pela OCI (rede, gateway, broadcast)
= 1 IP utilizável → 1 recurso = 100%
A /30 é a menor subnet possível.
⚠️ A porcentagem da VCN ≠ a porcentagem da subnet. Uma subnet pode estar em 100%, mas, dentro de uma VCN /16 com 65.536 IPs, a VCN aparece com 0,02%.

4. Filtros

Filtro	Exemplo da demo
Resource	Buscar subnets pelo nome (Priv30)
Address type	Ver só os IPv6 alocados pela Oracle
Utilization ≥	VCNs com 20% ou mais de uso

5. Dentro da subnet: Subnet → IP Administration → IP Address Insights → relaciona cada IP privado ao IP público, mostrando se cada um é reservado ou efêmero

Escopo: regional. Em outra região, você vê o consolidado daquela região.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab

Vale abrir a ferramenta agora, porque leva 2 minutos e responde uma pergunta importante para o futuro: as VCNs das suas VMs se sobrepõem? Se você as criou pelo wizard ou junto com as instâncias, é bem provável que todas usem 10.0.0.0/16.

Hoje isso não é problema, já que você conecta as VMs pelo Tailscale, sem peering. Mas se um dia quiser ligar as VCNs nativamente (por LPG ou DRG), não vai dar. Então, para qualquer VCN nova (como a do GPS em camadas), escolha um CIDR diferente desde o início, por exemplo 10.1.0.0/16, 10.2.0.0/16...
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Para que serve: visão consolidada dos IPs da região, detecção de overlap, utilização e correlação privado ↔ público.
Overlap não impede a criação da VCN, mas impede o peering.
/30 = 4 IPs − 3 reservados = 1 utilizável.
A utilização da VCN e a da subnet são calculadas separadamente.
A ferramenta é regional.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Para que serve o IP Address Insights?
O que significa o aviso de overlap? Ele impede que as VCNs funcionem?
Por que uma subnet /30 com um único recurso aparece com 100% de uso?
Por que uma subnet a 100% pode estar numa VCN que mostra só 0,02%?
Qual é o escopo da ferramenta: tenancy, região ou compartment?
## Referências
- Documentação oficial da OCI: link da página relacionada