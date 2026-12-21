# Módulo 05 · Aula 2 — CIDR Blocks Part2

> 📅 Data: 2026-12-18 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
A parte 2 fecha o assunto com três peças: a divisão do IP em parte de rede e parte de host, a máscara de sub-rede (outro jeito de escrever o /x) e a operação AND lógico, que descobre o endereço da rede a partir de qualquer IP. Também apresenta o subnetting, que é quebrar uma rede grande em redes menores.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  Rede × Host

192.168.1.2/24
└─ 24 bits ─┘└ 8 ┘
  REDE      HOST
 (fixos)  (variam: .0 a .255)
/24 → os 24 primeiros bits identificam a rede, e os 8 últimos identificam o host (cada máquina).
/16 → os 16 primeiros bits são a rede, e os hosts vão de x.x.0.0 a x.x.255.255.

Máscara de sub-rede = o /x escrito em decimal. São 1s nos bits de rede e 0s nos bits de host:

Prefixo	Máscara	Por quê
/8	255.0.0.0	8 bits ligados
/16	255.255.0.0	16 bits ligados
/24	255.255.255.0	24 bits ligados

AND lógico: o resultado só é 1 se os DOIS bits forem 1

1 AND 1 = 1
1 AND 0 = 0
0 AND 0 = 0

Exemplo da aula: o IP 192.168.1.2 com máscara /24

IP:      11000000.10101000.00000001.00000010   (192.168.1.2)
Máscara: 11111111.11111111.11111111.00000000   (255.255.255.0)
AND:     11000000.10101000.00000001.00000000   (192.168.1.0) ← endereço da REDE

A máscara "apaga" a parte de host e mantém só a rede.

Subnetting: dividir um CIDR grande em pedaços menores. Por exemplo, de um /16 dá para tirar várias /24. É exatamente o que você faz ao criar subnets dentro de uma VCN, e vai ser o foco das próximas aulas. |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
A1 ou numa E2, rode:

bash
ip -4 addr show

Você vai ver algo como inet 10.0.0.x/24. Com o que aprendeu agora, já consegue dizer qual é a rede da sua subnet e quantos IPs cabem nela. E quando entrarmos em Security Lists, as regras do tipo "liberar a porta 22 para 10.0.0.0/16" vão fazer muito mais sentido.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
"Número pequeno = rede grande." Entre um /16 e um /24, a /16 é a maior (2^16 contra 2^8). O instrutor repetiu isso de propósito, porque cai em prova.
O endereço da rede é o primeiro IP da faixa, com todos os bits de host em 0. Não pode ser dado a uma máquina, e por isso a OCI o reserva.
Máscara e prefixo são a mesma informação: 255.255.255.0 = /24. A prova pode usar qualquer uma das duas formas.
Para achar a rede de um IP, não precisa converter tudo para binário quando o prefixo é /8, /16 ou /24. Basta zerar os octetos de host: 10.0.5.77/16 → rede 10.0.0.0.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a máscara em decimal de um /16?
Qual é o endereço de rede de 172.16.45.10/16?
No IP 10.0.3.25/24, quais bits são de rede e quais são de host?
Faça o AND de 11001100 com 11110000.
Entre 10.0.0.0/20 e 10.0.0.0/28, qual é a rede maior? Quantos IPs tem cada uma?
## Referências
- Documentação oficial da OCI: link da página relacionada