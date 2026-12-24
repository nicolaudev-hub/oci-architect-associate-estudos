# Módulo 09 · Aula 02 — Load Balancer - Parte 1

> 📅 Data: 2026-12-24 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
O Load Balancer é o ponto de entrada único que recebe as requisições dos clientes e as distribui entre vários servidores de backend. Com isso, você ganha escala, melhor uso dos recursos e alta disponibilidade. A aula também começa a apresentar os 9 conceitos do LB, e cobre os 4 primeiros: backend server, backend set, health check e listener.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**

    Cliente ──► Load Balancer (ponto de entrada único) ──┬──► Backend 1
                                                         ├──► Backend 2
                                                         └──► Backend 3

**Benefícios**

| Benefício | Por quê |
|---|---|
| Escala | Dá para adicionar mais servidores de backend a qualquer momento |
| Uso dos recursos | O tráfego é distribuído segundo as políticas de balanceamento, sem sobrecarregar um servidor só |
| Alta disponibilidade | Se um servidor ficar ruim, o LB continua mandando o tráfego para os outros |

**Público × privado**

| Tipo | IP | Alcance |
|---|---|---|
| Público | IP público | Acessível pela internet |
| Privado | IP privado, da subnet onde o LB está | Visível só dentro da VCN |

**Os 4 primeiros conceitos**

| # | Conceito | O que é |
|---|---|---|
| 1 | Backend server | O servidor que gera o conteúdo e recebe o tráfego (TCP ou HTTP) repassado pelo LB |
| 2 | Backend set | Uma entidade lógica = lista de backend servers + health check policy + load balancing policy |
| 3 | Health check policy | Um teste para saber se o backend está disponível. Se ele falhar, o LB tira o servidor de rotação |
| 4 | Listener | O que "escuta" o tráfego que chega no IP do LB. É configurado com protocolo + porta |

**Os dois tipos de health check**

| Nível | Como testa |
|---|---|
| TCP | Tenta abrir uma conexão |
| HTTP | Faz uma requisição a uma URI específica e valida a resposta |

**Protocolos do listener:** HTTP, HTTP/2, HTTPS e TCP. É preciso pelo menos um listener para cada tipo de tráfego.
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O Caddy que você vai usar na A1 é um reverse proxy, e ele faz um papel parecido com o de um Load Balancer: recebe as requisições num ponto só e repassa para os serviços internos (o backend Java, o OSRM). Se um dia o GPS precisar de mais de uma instância, o próximo passo natural seria um Load Balancer da OCI na frente delas.

O health check HTTP também conversa com o seu Prometheus: um endpoint como /health no backend serviria tanto para o LB saber se o servidor está de pé quanto para o monitoramento.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Backend set = backend servers + health check + política de balanceamento. As três coisas juntas.
- O health check tira o servidor com falha de rotação, e é isso que garante a alta disponibilidade.
- Health check TCP = tentativa de conexão. HTTP = requisição a uma URI + validação da resposta.
- Listener = protocolo + porta, e precisa existir pelo menos um por tipo de tráfego.
- LB privado: o IP vem da subnet onde ele está, e ele só é visível dentro da VCN.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Cite os três benefícios de um Load Balancer.
2. Qual é a diferença entre um LB público e um privado? De onde vem o IP do LB privado?
3. O que compõe um backend set?
4. Qual é a diferença entre um health check TCP e um HTTP? O que acontece com um backend que falha no teste?
5. O que é um listener, e quais protocolos ele suporta?
## Referências
- Documentação oficial da OCI: link da página relacionada
