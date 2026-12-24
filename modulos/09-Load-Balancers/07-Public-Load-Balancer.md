# Módulo 09 · Aula 07 — Public Load Balancer

> 📅 Data: 2026-12-24 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
O Load Balancer público fica sempre numa subnet pública, tem IP público e recebe tráfego direto da internet. O escopo dele é regional: a OCI cria um par de LBs (um primário e um standby) em ADs diferentes, com um IP público "flutuante" que passa para o standby se o primário falhar. Assim, o serviço continua no ar mesmo se um AD inteiro cair.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Onde o LB público pode ficar**
- ✅ Só numa subnet pública
- ❌ Nunca numa subnet privada

**Escopo: regional.** Numa região com vários ADs, ele precisa de:
- uma subnet regional, ou
- se não houver subnet regional, duas subnets específicas de AD (em ADs diferentes)

**O par primário + standby**

    Região com 3 ADs
    ├── AD1: LB primário (ativo)   ◄── IP público flutuante
    └── AD2: LB standby
    Se o AD1 cair → o IP público passa para o standby no AD2

- A OCI cria os dois LBs automaticamente, cada um num AD diferente
- Os dois são equivalentes, e você não escolhe qual é o primário
- O IP público é flutuante: fica no ativo e, no failover, passa para o standby

**IPs consumidos**
- Cada LB do par usa 1 IP privado da subnet onde está → 2 IPs privados no total
- Mais o IP público (o flutuante)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Repare no detalhe dos IPs privados: um LB "gasta" 2 IPs da subnet. Lembra da subnet /30 da aula 6.8, que tinha só 1 IP utilizável? Ela não serviria para um Load Balancer. Ao planejar subnets para LBs, deixe espaço sobrando.

Sobre a sua região: a sua home region tem um único AD. A aula fala de regiões com vários ADs. Numa região com um AD só, a OCI separa o par de outro jeito (por fault domain, dentro do mesmo AD). Vale conferir na documentação se você for montar um LB no seu lab.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- LB público = subnet pública + IP público + recebe tráfego da internet.
- Não dá para criar LB público em subnet privada.
- Escopo regional.
- Região multi-AD: subnet regional ou duas subnets específicas de AD.
- Primário e standby ficam em ADs diferentes, são equivalentes e você não escolhe qual é qual.
- O IP público é flutuante e muda de LB no failover.
- O par consome 2 IPs privados da subnet, mais 1 IP público.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Em que tipo de subnet o LB público pode ser criado?
2. Numa região com vários ADs, que subnets o LB público exige?
3. Como funciona o par primário + standby? Você escolhe qual é o primário?
4. O que é o IP público flutuante, e o que acontece com ele no failover?
5. Quantos IPs privados da subnet um LB público consome? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada
