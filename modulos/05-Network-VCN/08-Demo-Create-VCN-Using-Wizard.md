# Módulo 05 · Aula 8 — Demo Create VCN Using Wizard

> 📅 Data: 2026-12-18 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
O VCN Wizard monta uma rede completa e pronta para uso com poucos cliques: VCN, subnets pública e privada, gateways, route tables com regras e security lists. É o oposto da criação manual da aula 5.7, que só gerava o esqueleto.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| As duas opções do wizard
Opção	O que cria
1. VCN with Internet Connectivity	VCN + subnet pública + subnet privada + Internet Gateway + NAT Gateway + Service Gateway
2. VCN with Internet Connectivity + Site-to-Site VPN	VCN + subnets pública e privada + Internet Gateway + DRG (Dynamic Routing Gateway), ligado por VPN ao CPE, o equipamento da sua rede on-premises
🔎 O que a opção 1 entregou na demo

Subnet pública

Usa a security list padrão e a route table padrão.
Route table padrão com 1 regra: 0.0.0.0/0 → Internet Gateway

Subnet privada

Tem security list própria e route table própria.
Route table privada com 2 regras: 0.0.0.0/0 → NAT Gateway e todos os serviços da Oracle → Service Gateway  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com o lab
Abra VCN → Routing no console e veja quantas regras a sua route table tem. Se só houver 0.0.0.0/0 → Internet Gateway, a sua VCN segue o padrão da subnet pública.
Pense na arquitetura ideal do GPS: o Caddy na subnet pública, e o OSRM e o backend numa subnet privada, saindo só pelo NAT. O wizard monta essa base em 1 minuto.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Manual × Wizard: essa comparação cai

	Manual (5.7)	Wizard (5.8)
Subnets	❌ Nenhuma	✅ Pública + privada
Gateways	❌ Nenhum	✅ IGW + NAT + SGW
Route tables	Padrão, vazia	Padrão (1 regra) + privada (2 regras)
DNS hostnames	✅ Personalizável	Só liga/desliga
Pública usa os padrões; privada recebe os próprios (security list e route table).
Subnet privada sai pelo NAT e chega aos serviços da Oracle pelo Service Gateway.
Os CIDRs das subnets precisam estar dentro do CIDR da VCN. Se você mudar o CIDR da VCN e esquecer de ajustar as subnets, o wizard dá erro.
DRG + CPE = conexão com o data center on-premises via VPN site-to-site. O DRG vai ter aula própria mais adiante.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quais componentes a opção 1 do wizard cria?
Que regras tem a route table da subnet privada, e para que serve cada uma?
A subnet pública usa a security list padrão ou uma própria?
Qual é a diferença entre as opções 1 e 2 do wizard? O que é o CPE?
Cite duas diferenças entre a criação manual e o wizard.
## Referências
- Documentação oficial da OCI: link da página relacionada