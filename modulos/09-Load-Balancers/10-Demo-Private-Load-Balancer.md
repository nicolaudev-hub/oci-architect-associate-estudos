# Módulo 09 · Aula 10 — Demo: Private Load Balancer

> 📅 Data: 2026-12-24 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo traz uma surpresa: um Load Balancer privado pode ficar numa subnet pública. Na criação, o LB público só oferece subnets públicas, mas o LB privado oferece as duas. O motivo é que numa subnet pública o IP público é opcional, então um recurso só com IP privado pode morar nela. O teste é feito pelo Cloud Shell conectado à rede privada.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. A diferença na tela de criação**

| Tipo de LB | Subnets oferecidas | Por quê |
|---|---|---|
| Público | Só públicas | Recursos numa subnet privada nunca têm IP público |
| Privado | Privadas e públicas | Numa subnet pública, o IP público é opcional |

**2. Criar o LB privado (numa subnet pública)**
- Nome: Demo_private_LB → tipo: privado → subnet: a pública
- Shape flexível: 15 Mbps
- Backend set: weighted round robin, com as mesmas VMs da demo anterior (VM1 e VM3). Os mesmos servidores podem servir vários LBs
- Health check: HTTP porta 80 → backend set "private demo" → regras de segurança configuradas manualmente
- Listener: HTTP

**3. Testar pelo Cloud Shell com rede privada**
- Cloud Shell → Ephemeral private network setup → VCN da demo → subnet pública (como endpoint privado, sem IP público)
- curl 10.0.1.28 (o IP privado do LB) → VM1, VM3, VM1, VM3... ✅
- curl oracle.com → ❌ não funciona mais, porque o Cloud Shell está na rede privada e sem acesso público
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Esta demo reforça uma ideia do módulo 5 que costuma confundir: "subnet pública" não significa "tudo aqui é público". Ela só permite IP público. O que de fato define se um recurso é exposto é a combinação de IP público + rota pelo Internet Gateway + regras de segurança.

Na prática, porém, colocar recursos internos numa subnet privada é mais seguro, porque ali é impossível alguém atribuir um IP público por engano.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- LB privado pode ficar numa subnet privada ou numa subnet pública.
- LB público só pode ficar numa subnet pública.
- Numa subnet pública, o IP público é opcional. Numa subnet privada, ele é proibido.
- O mesmo conjunto de servidores pode ser backend de vários LBs.
- O LB privado só é acessível de dentro da VCN. Para testar de fora, é preciso um ponto de acesso interno (aqui, o Cloud Shell com rede privada).
- O Cloud Shell com rede privada perde o acesso à internet pública (como na aula 5.21).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que, ao criar um LB público, só aparecem subnets públicas?
2. Por que um LB privado pode ser criado numa subnet pública?
3. Como a demo testou o LB privado, se ele não é acessível pela internet?
4. Por que o curl oracle.com parou de funcionar no Cloud Shell?
5. Os mesmos servidores de backend podem atender a dois LBs diferentes?
## Referências
- Documentação oficial da OCI: link da página relacionada
