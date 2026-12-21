# Módulo 05 · Aula 5 — Subnets Part1

> 📅 Data: 2026-12-18 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
A subnet é um pedaço da VCN com o seu próprio bloco CIDR, e é dentro dela que as VMs ficam. As escolhas que você faz ao criar uma subnet (regional ou por AD, pública ou privada, quais route table, security list e DHCP options usar) valem para todas as instâncias que estiverem nela.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| A subnet também usa CIDR, e precisa caber dentro da VCN

VCN 10.0.0.0/16
├── Subnet A  10.0.1.0/24
└── Subnet B  10.0.2.0/24

Os CIDRs das subnets não podem se sobrepor

Par	Sobrepõe?	Por quê
10.0.0.0/16 e 10.0.1.0/24	✅ Sim	A /24 está dentro da /16
10.0.1.0/24 e 10.0.2.0/24	❌ Não	Faixas diferentes: .1.x e .2.x

Assim como na VCN, dá para alterar o CIDR da subnet depois de criada.

Dois tipos de subnet quanto ao AD

Tipo	Onde vive	Observação
Específica de AD	Em um único AD	Modelo mais antigo
Regional	Abrange todos os ADs da região	✅ Recomendada (melhor prática)

Numa região com um AD só, como São Paulo ou Vinhedo, as duas opções dão no mesmo.

A configuração é herdada. A route table, a security list e as DHCP options associadas à subnet são herdadas por todas as VMs dentro dela.

Pública × Privada

	Pública	Privada
IPs da VNIC	Privado + público	Só privado
Uso típico	Servidores web	Bancos de dados, backends  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
As suas VMs têm IP público, então estão numa subnet pública. Confira no console em VCN → Subnets: lá aparece se ela é Regional e se é Public.
O desenho "web na pública, banco na privada" é o padrão da indústria. Pensando no GPS na A1: o Caddy (porta de entrada) ficaria exposto, e os serviços internos (OSRM e backend Java) não precisariam ser acessíveis de fora. Hoje, como tudo está numa VM só, quem faz esse isolamento são as portas abertas. Numa arquitetura maior, seriam subnets separadas.
Isso já é argumento de entrevista: "Eu colocaria o banco numa subnet privada, sem IP público, com saída só pelo NAT Gateway."
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Pública ou privada é decidido na criação e NÃO muda depois. Se errou, precisa criar outra subnet. Isso cai bastante.
O CIDR da subnet pode ser alterado depois. Não confunda com o ponto anterior: o tamanho muda, o tipo não.
Regional = recomendada. Se a questão perguntar qual é a melhor prática, a resposta é subnet regional.
Subnets não podem se sobrepor, e todas precisam estar dentro do CIDR da VCN.
Subnet privada = VM sem IP público. Para sair para a internet, ela vai precisar do NAT Gateway (aula anterior).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
10.0.0.0/24 e 10.0.0.128/25 se sobrepõem? Por quê?
Qual é a diferença entre subnet regional e subnet específica de AD? Qual é a recomendada?
Depois de criada, dá para transformar uma subnet privada em pública? E alterar o CIDR dela?
Se você associar uma route table a uma subnet, quem é afetado?
Onde você colocaria um servidor de banco de dados, e por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada