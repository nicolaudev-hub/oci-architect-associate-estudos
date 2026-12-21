# Módulo XX · Aula YY — Título da aula

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
Esta parte é só revisão da 5.5, com slides. O único detalhe novo é a definição formal: uma subnet é uma faixa contígua de IPs, escrita em notação CIDR.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| O que a aula reforçou
Contígua = os IPs são sequenciais, sem buracos. A faixa vai de 10.0.1.0 a 10.0.1.255, sem pular nenhum.
O diagrama mostrava as subnets A, B e C específicas de AD (uma em cada AD) e a D regional, abrangendo os três ADs.
A tela de criação da subnet tem os campos que você vai preencher na prática:
CIDR block
Tipo: regional ou específica de AD
Route table
Acesso: pública ou privada ← ⚠️ não muda depois
DHCP options
Security list

Esses campos explicam por que a subnet é a unidade de configuração: tudo o que está nessa tela é herdado pelas VMs.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Dica para o repositório

Como a parte 2 não traz conteúdo novo, vale juntar as duas num arquivo só, como 05-subnets.md, e acrescentar a definição de "faixa contígua" e a lista dos campos da tela de criação. Fica mais fácil de revisar depois.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
O mesmo da parte 1, porque é ali que estão as pegadinhas:

Pública/privada não muda depois da criação; o CIDR, sim.
Subnets não se sobrepõem.
Regional = recomendada.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->

## Referências
- Documentação oficial da OCI: link da página relacionada