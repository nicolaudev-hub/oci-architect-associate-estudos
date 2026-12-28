# Módulo 10 · Aula 12 — Traffic Management: tipos de política

> 📅 Data: 2026-12-28 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A aula detalha os 5 tipos de steering policy e, mais importante para a prova, os casos de uso de cada um: failover automático, migração gradual para a nuvem, divisão de usuários por país, testes com usuários internos (canary) e serviços "zero-rating" por operadora. O Traffic Management também é agnóstico: os endpoints podem estar na OCI, em outra nuvem ou no on-premises, desde que sejam públicos.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os 5 tipos de steering policy**

| Tipo | Como decide | Exemplo |
|---|---|---|
| Failover | Por ordem de prioridade: primário e secundário, monitorados por health check | O primário caiu → o tráfego DNS vai para o secundário automaticamente |
| Load balancer | Distribui entre vários endpoints, com pesos | 50/50, ou 10% para um e 90% para outro. Se um ficar ruim, o tráfego vai para o outro |
| Geolocation | Pela localização do usuário | Usuários da Austrália → um endpoint. De outro país → outro endpoint |
| ASN steering | Pelo ASN (a rede/operadora) de onde vem a consulta | Consultas de um ASN específico → um endpoint específico |
| IP prefix | Pelo prefixo de IP de onde vem a consulta | Consultas da faixa de IP da empresa → um endpoint diferente |

**Casos de uso (a parte que mais cai em cenários)**

| Caso de uso | Policy |
|---|---|
| Failover automático entre servidor primário e secundário | Failover |
| Migração para a nuvem: começar com 10% do tráfego no recurso novo e ir aumentando até migrar tudo | Load balancer (com pesos) |
| Distribuir carga entre muitos servidores (escala) | Load balancer |
| Dividir os usuários do mundo por região ou país | Geolocation |
| Canary testing: respostas diferentes para usuários internos e externos | IP prefix |
| Zero-rating: os ASNs de operadoras parceiras vão para recursos gratuitos, e o resto para recursos pagos | ASN steering |

**Agnóstico:** os endpoints podem estar na OCI, em outros provedores de nuvem ou no seu data center. O único requisito é estarem expostos publicamente (resolvíveis pela internet).

  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O caso da migração gradual é exatamente o que você poderia fazer ao mover o GPS da E2 para a A1: deixar 90% do tráfego na E2 e mandar 10% para a A1, conferir se está tudo funcionando (pelo Grafana) e ir aumentando até 100%. Na indústria, isso se chama migração por "canary" ou "blue-green", e é um ótimo assunto para entrevista de DevOps: mostra que você sabe migrar sem derrubar o serviço.

Macete para os nomes na prova:
- Geolocation → onde o usuário está
- IP prefix → de qual faixa de IP ele vem
- ASN → de qual rede ou operadora ele vem

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- 5 tipos: failover, load balancer, geolocation, ASN e IP prefix.
- Failover usa health check para detectar a falha do primário.
- Load balancer aceita pesos (como 10/90), e é a escolha para migração gradual.
- Geolocation = pela localização física do usuário (ex.: por país).
- IP prefix = pela faixa de IP de origem, e é a escolha para canary testing (internos × externos).
- ASN = pela rede/operadora de origem, e é a escolha para zero-rating.
- O Traffic Management é agnóstico: endpoints na OCI, em outra nuvem ou no on-premises, desde que públicos.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os 5 tipos de steering policy?
2. Qual policy você usaria para migrar gradualmente uma aplicação para a nuvem? Como?
3. Qual policy permite dar respostas diferentes para funcionários e para clientes?
4. O que é zero-rating, e qual policy o implementa?
5. Os endpoints do Traffic Management precisam estar na OCI?
## Referências
- Documentação oficial da OCI: link da página relacionada
