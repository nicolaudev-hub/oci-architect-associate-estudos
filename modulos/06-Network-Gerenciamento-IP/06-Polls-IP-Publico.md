# Módulo 06 · Aula 6 - IP POOLS

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
Um Public IP Pool é um conjunto de blocos IPv4, exclusivo da sua tenancy, formado a partir dos IPs que você trouxe com o BYOIP. Ele é o "estoque" de onde você tira IPs públicos seus para os recursos da OCI, de duas formas: reservando um IP ou lançando o recurso direto do pool.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| De onde vem o pool

Bloco BYOIP (ex.: /24 da empresa)
   └── Public IP Pool  ← o bloco inteiro OU só uma parte
         ├── Opção 1: criar um IP RESERVADO → associar a um recurso
         └── Opção 2: DIRECT LAUNCH → o recurso já nasce com um IP do pool
Pré-requisito: primeiro você importa os IPs via BYOIP (aula 6.5)
Exclusivo da tenancy: ninguém de fora usa
Só IPv4. O IPv6 não usa IP pools.

As duas formas de usar

Opção	Como funciona
IP reservado a partir do pool	Você cria um IP reservado (aula 6.4) com origem = o seu pool, e o associa a um NAT Gateway, Load Balancer ou instância
Direct launch from pool	Você lança o recurso e ele recebe um IP direto do pool, sem precisar criar a reserva antes

Limites dos blocos no pool

	Tamanho
Mínimo	/28 (16 IPs)
Máximo	/24 (256 IPs)

O pool pode ter zero ou mais faixas CIDR.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com a aula anterior

Lembra do campo "IP address source" na criação do IP reservado (aula 6.4)? Ali aparecia "Oracle". Se a tenancy tiver um IP pool, ele aparece como segunda opção. É assim que o IP reservado passa a sair dos seus IPs, e não dos da Oracle.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
IP Pool = só IPv4.
Pré-requisito: BYOIP. Não existe pool sem importar IPs antes.
O pool pode ser o bloco BYOIP inteiro ou só uma parte dele.
Duas formas de uso: IP reservado ou direct launch.
Faixas do pool: de /28 a /24. ⚠️ Não confunda com os limites do BYOIP, que vão de /24 a /8 (aula 6.5).
Recurso	Faixa permitida
VCN	/16 a /30
BYOIP (IPv4)	/24 a /8
IP Pool	/28 a /24

Essa tabelinha resolve várias questões de prova.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
O que é um Public IP Pool, e qual é o pré-requisito para criá-lo?
Quais são as duas formas de usar um IP do pool?
Os IP pools funcionam com IPv6?
Qual é o tamanho mínimo e máximo de uma faixa no pool? Compare com os limites do BYOIP.
## Referências
- Documentação oficial da OCI: link da página relacionada