# Módulo 09 · Aula 13 — Web Application Acceleration: visão geral

> 📅 Data: 2026-12-24 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
O Web Application Acceleration (WAA) acelera o tráfego de um Load Balancer de camada 7 (HTTP) usando cache e compressão. Ele funciona em duas peças: uma política, que define o que vai ser feito (só cache, ou cache + compressão), e um acceleration resource, que liga essa política a um Load Balancer específico.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **As duas técnicas e o que cada uma resolve**

| Técnica | O que resolve |
|---|---|
| Cache | Melhora o desempenho da aplicação e diminui a carga nos servidores de backend (respostas repetidas saem do cache, sem chegar ao servidor) |
| Compressão | Diminui a carga na rede e, com isso, a latência (menos dados trafegando) |

**As duas peças do WAA**

    Política de WAA (cache, ou cache + compressão)
         │
    Acceleration resource (liga a política a UM Load Balancer)
         │
    Load Balancer de camada 7

1. Política de WAA: na criação, você escolhe só cache ou cache + compressão
2. Acceleration resource: associa a política a um Load Balancer específico. Só criar a política não basta.

**Uma política, vários LBs:** a mesma política pode ser usada em vários Load Balancers, desde que você crie um acceleration resource separado para cada um.

**Resultados esperados:** acelerar o tráfego do LB, melhorar a experiência do usuário, reduzir a latência da aplicação e reduzir a carga nos servidores de backend.
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O GPS tem um caso perfeito para cache: os tiles do mapa. As mesmas imagens de mapa são pedidas várias vezes por usuários diferentes. Com cache na frente, a maior parte dessas requisições nem chega ao servidor de tiles, e ele fica livre para o que realmente precisa processar, como o cálculo de rotas do OSRM. O Caddy também consegue fazer compressão (gzip, zstd), que é a mesma ideia da segunda técnica do WAA.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- WAA = acelera Load Balancer de camada 7 (HTTP). Não se aplica ao NLB.
- Técnicas: cache e compressão.
- Política: só cache, ou cache + compressão (não existe "só compressão" entre as opções citadas na aula).
- Política sozinha não faz nada: precisa do acceleration resource para ser ligada ao LB.
- 1 política → vários LBs, mas um acceleration resource por LB.
- Cache → menos carga no backend. Compressão → menos carga na rede e menor latência.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que tipo de Load Balancer o WAA acelera?
2. Quais são as duas técnicas do WAA, e que problema cada uma resolve?
3. Quais são as duas peças necessárias para o WAA funcionar?
4. Dá para usar a mesma política de WAA em três Load Balancers? O que é preciso criar?
5. No seu projeto de GPS, que tipo de conteúdo se beneficiaria mais de cache?
## Referências
- Documentação oficial da OCI: link da página relacionada
