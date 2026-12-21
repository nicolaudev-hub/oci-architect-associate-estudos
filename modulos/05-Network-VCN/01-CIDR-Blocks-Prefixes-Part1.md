# Módulo 05 · Aula 1 — CIDR Blocks

> 📅 Data: 2026-12-18 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
CIDR (Classless Inter-Domain Routing) é um jeito compacto de escrever uma faixa de endereços IP. Em vez de escrever "de 10.0.0.0 até 10.0.255.255", você escreve 10.0.0.0/16. O número depois da barra diz quantos bits do começo são fixos, e os bits que sobram definem quantos IPs cabem na faixa.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Formato: A.B.C.D/x, ou seja, um IP + barra + o comprimento do prefixo.

IPv4 = 32 bits = 4 octetos de 8 bits cada.

10   .  0   .  0   .  0
8 bits  8 bits 8 bits 8 bits  = 32 bits

O /x é a quantidade de bits travados.

10.0.0.0/16 → os 2 primeiros octetos (16 bits) ficam fixos em 10.0, e os outros 16 bits variam.
Faixa: 10.0.0.0 → 10.0.255.255

Fórmula da quantidade de IPs

nº de IPs = 2^(32 − prefixo)
/16 → 2^16 = 65.536 IPs
/24 → 2^8  = 256 IPs

Conversão decimal → binário. Os valores de cada posição são, da esquerda para a direita:

128  64  32  16  8  4  2  1

Para converter, você "liga" (põe 1) nos valores que somados dão o número:

Decimal	Soma	Binário
10	8 + 2	00001010
192	128 + 64	11000000
168	128 + 32 + 8	10101000
0	—	00000000
2	2	00000010  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
A sua VCN na OCI tem um bloco CIDR, provavelmente algo como 10.0.0.0/16, e cada subnet usa um pedaço dele.
O Tailscale distribui IPs 100.x.x.x, que vêm da faixa 100.64.0.0/10.
O Docker cria por padrão a rede 172.17.0.0/16.

Esse conhecimento evita um problema real: faixas sobrepostas. Se duas redes usam o mesmo CIDR, o roteamento quebra. Isso vai ser importante no módulo 1 da trilha, com Docker na A1. Quer conferir? Rode ip a na A1 e veja os CIDRs de cada interface.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Quanto MAIOR o prefixo, MENOR a rede. O /16 tem 65.536 IPs, enquanto o /24 tem só 256. Essa inversão costuma confundir.
Cada +1 no prefixo corta a rede pela metade: o /24 tem 256 IPs, o /25 tem 128 e o /26 tem 64.
Regras da OCI que costumam cair (não estão nesta aula, mas vale já guardar):
Uma VCN aceita CIDR de /16 até /30.
Em toda subnet, a OCI reserva 3 IPs: os dois primeiros e o último. Uma /24 dá 256 − 3 = 253 IPs utilizáveis.
Na prova, o cálculo de IPs é sempre 2^(32 − x). Não tente decorar tabela, faça a conta.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quantos IPs existem em 10.0.0.0/20? (Use a fórmula.)
Escreva em CIDR a faixa 192.168.1.0 → 192.168.1.255.
Converta 172 para binário.
O que tem mais IPs: um /26 ou um /22? Quantas vezes mais?
Uma subnet 10.0.1.0/24 na OCI tem quantos IPs utilizáveis? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada