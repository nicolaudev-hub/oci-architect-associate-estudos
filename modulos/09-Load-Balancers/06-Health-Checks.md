# Módulo 09 · Aula 06 — Health Checks

> 📅 Data: 2026-12-24 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
O health check é o "exame médico" que o Load Balancer faz nos backends o tempo todo: se um servidor não responde, o LB tira ele de rotação temporariamente e para de mandar tráfego para ele. A aula mostra os dois tipos de teste (TCP e HTTP) e os parâmetros que controlam a frequência e a tolerância a falhas.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **A analogia:** quando estamos doentes, o gestor não passa trabalho para nós. Quando um backend está "doente", o LB não manda tráfego para ele, até ele se recuperar.

**Os dois tipos de health check**

| Nível | Como testa |
|---|---|
| TCP | Tenta abrir uma conexão |
| HTTP | Faz uma requisição e verifica a resposta |

Regra: o protocolo do health check precisa combinar com o serviço ou a aplicação que roda no backend.

**Onde o status de saúde aparece:** em três níveis: no backend, no backend set e no Load Balancer como um todo.

**Os parâmetros**

| Parâmetro | O que define | Padrão |
|---|---|---|
| Protocolo | HTTP ou TCP | — |
| Interval (ms) | De quanto em quanto tempo o teste roda | 10.000 ms (10 s) |
| Timeout (ms) | O tempo máximo esperando a resposta. Se responder dentro desse tempo, o teste passou | 3.000 ms (3 s), no exemplo da aula |
| Number of retries | Quantas falhas seguidas até o backend ser marcado como "unhealthy" | 3 |

**O retries vale nos dois sentidos:** o mesmo número de tentativas é usado para marcar o backend como "unhealthy" e para considerá-lo saudável de novo, na recuperação.

**Exemplo com os padrões:** o teste roda a cada 10 s e espera até 3 s pela resposta. Depois de 3 falhas seguidas, o backend sai de rotação.
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O health check é a mesma ideia do alerta que você montou no Grafana: a regra "VM fora do ar" usa up{job="node"} < 1 com um período de espera (pending) de 2 minutos antes de disparar. Os dois evitam "alarme falso" da mesma forma: não reagem a uma falha isolada, só a uma falha que se repete. No LB, quem faz isso é o número de retries. No Grafana, é o tempo de pending.

Dica prática: um health check TCP só confirma que a porta está aberta. A aplicação pode estar travada e ainda assim aceitar conexões. Por isso, para aplicações web, o health check HTTP num endpoint como /health é mais confiável: ele prova que a aplicação está respondendo de verdade.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Backend que falha no health check sai de rotação temporariamente, e volta quando passar de novo.
- TCP = tentativa de conexão. HTTP = requisição.
- O protocolo do health check deve combinar com a aplicação.
- Interval padrão: 10 s (10.000 ms).
- Retries padrão: 3, e vale tanto para marcar como unhealthy quanto para recuperar.
- Timeout = o tempo máximo de espera pela resposta de cada teste.
- O status de saúde aparece em três níveis: backend, backend set e Load Balancer.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que acontece com um backend que falha no health check?
2. Qual é a diferença entre o health check TCP e o HTTP?
3. Quais são os valores padrão do interval e do número de retries?
4. Para que serve o timeout?
5. Por que um health check HTTP costuma ser mais confiável que um TCP para aplicações web?
## Referências
- Documentação oficial da OCI: link da página relacionada
