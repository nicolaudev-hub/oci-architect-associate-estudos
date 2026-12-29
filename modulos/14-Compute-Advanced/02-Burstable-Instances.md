# Módulo 14 · Aula 02 — Burstable Instances

> 📅 Data: 2026-12-29 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
Uma burstable instance é uma VM que, na maior parte do tempo, usa só uma fração da CPU (o baseline) e pode "estourar" (burst) até as OCPUs completas nos picos ocasionais. Ela é cobrada pelo baseline, então sai mais barata que uma instância comum com o mesmo número de OCPUs. Serve para cargas que ficam quase sempre ociosas, com picos de vez em quando.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Na criação, você define:
  1. O total de OCPUs (o máximo que ela pode usar no burst)
  2. A opção burstable
  3. O baseline: 12,5% ou 50% de cada core
- O baseline é o mínimo de CPU que pode ser usado de forma constante
- Exemplo: 4 OCPUs com baseline de 12,5% → usa 0,5 OCPU constante e pode chegar a 4 nos picos

**Quando o burst é permitido**
- Só se a média de uso de CPU da instância nas últimas 24 horas estiver abaixo do baseline
- Não há garantia de burst se o host físico estiver sobrecarregado (oversubscribed)
- Só a CPU faz burst. A memória não

**Cobrança**
- Pelo baseline, mesmo quando a instância passa dele no burst

**Shapes suportados (exemplos do slide)**
- VM.Standard3.Flex
- VM.Standard.E3.Flex
- VM.Standard.E4.Flex (a transcrição diz "F4", mas provavelmente é E4; confira no slide)

**Casos de uso**
- Microsserviços
- Ambientes de dev e teste
- Ferramentas de CI/CD
- Sites estáticos
- Sistemas de monitoramento  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Os casos de uso batem com o seu lab: o Grafana e o Prometheus de monitoramento, um runner de CI/CD e o GPS (que fica ocioso a maior parte do dia) são exemplos perfeitos de carga burstable. Na AWS, a ideia equivalente são as instâncias T (t3, t4g), que funcionam com "créditos de CPU". O conceito vai voltar lá.

Sobre a sua conta: as VMs Always Free (E2.1.Micro e A1) já têm regras próprias de CPU e não entram nessa lista de shapes, então o burstable seria pago. Para o lab, vale mais entender o conceito do que testar.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Os baselines possíveis são só dois: 12,5% ou 50%.
- A cobrança é pelo baseline, mesmo durante o burst.
- O burst depende da média das últimas 24 h estar abaixo do baseline.
- Não há garantia de burst se o host estiver sobrecarregado.
- A memória não faz burst, só a CPU.
- Só shapes flex específicos suportam burstable.
- Burstable não funciona em dedicated VM hosts (aula 13.17).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é uma burstable instance e para que tipo de carga ela serve?
2. Quais são os dois valores de baseline possíveis?
3. Uma instância com 2 OCPUs e baseline de 50% usa quanto de CPU constante?
4. Quando o sistema permite o burst?
5. A memória também faz burst?
6. Como a burstable é cobrada quando passa do baseline?
## Referências
- Documentação oficial da OCI: link da página relacionada
