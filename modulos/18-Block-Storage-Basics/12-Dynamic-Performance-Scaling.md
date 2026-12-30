# Módulo 18 · Aula 12 — Dynamic Performance Scaling

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
O dynamic performance scaling deixa a OCI ajustar sozinha o desempenho (os VPUs) de um volume, de duas formas. O performance-based autotune sobe ou desce o desempenho entre um mínimo (default) e um máximo que você define, conforme as métricas de uso do volume. O detached-volume autotune derruba o desempenho para Lower Cost (0 VPU) quando o volume é desanexado, e volta ao normal quando ele é anexado de novo. As duas opções podem funcionar juntas.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os 2 tipos de autotune**

| Tipo | Gatilho | O que faz |
|---|---|---|
| Performance-based | As métricas de desempenho do volume | Ajusta os VPUs entre o default e o máximo que você definiu |
| Detached-volume | O volume ser desanexado ou anexado | Desanexado → Lower Cost (0 VPU). Anexado de novo → volta para o default |

**Regras do performance-based**
- Você define dois valores:
  - Default VPUs per GB: o menor nível de desempenho quando o volume está anexado
  - Maximum VPUs per GB: o maior nível que o ajuste pode alcançar
- O default não pode ser 0 nem 120
- O máximo precisa ser pelo menos 10 VPUs/GB maior que o default
- Ao desligar o autotune, o volume volta para o default

**Métricas que o serviço monitora**
- Volume throttled operations: a soma das operações de I/O "seguradas" (throttled) num intervalo
- Volume guaranteed VPUs per GB
- Volume guaranteed IOPS
- Volume guaranteed throughput

**Detached-volume, na prática**
- Desanexado: Lower Cost (0 VPU), para block e para boot volumes
- Anexado de novo: volta ao default. Se o performance-based também estiver ativo, ele passa a ajustar a partir daí
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O detached-volume autotune é uma economia "invisível": boot volumes que você preservou ao apagar instâncias, ou volumes de teste desanexados, ficam parados pagando VPUs. Com o autotune ativo, eles caem para o custo mínimo. Vale ativar em tudo, como a demo 18.6 recomendou.

E a métrica "throttled operations" é a resposta para a pergunta de entrevista da aula anterior: se o volume está sendo "segurado" com frequência, ele chegou ao limite de IOPS ou de throughput. A solução pode ser aumentar os VPUs, aumentar o tamanho ou ativar o performance-based autotune.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Dois tipos: performance-based (por métricas) e detached-volume (por attach/detach).
- Performance-based: default + máximo em VPUs/GB.
- O default não pode ser 0 nem 120.
- O máximo precisa ser pelo menos 10 VPUs/GB acima do default.
- Desligar o performance-based = voltar ao default.
- Detached-volume: 0 VPU (Lower Cost) quando desanexado, para block e boot volumes.
- Reanexado: volta ao default, e o performance-based (se ativo) entra em ação.
- A métrica "throttled operations" indica que o volume está no limite.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os dois tipos de dynamic performance scaling?
2. O que você precisa definir no performance-based autotune, e quais são as regras desses valores?
3. O que acontece com o desempenho quando o performance-based autotune é desligado?
4. Que métricas a OCI usa para decidir se ajusta o desempenho?
5. O que o detached-volume autotune faz quando o volume é desanexado? E quando é anexado de novo?
6. As duas opções podem funcionar juntas? Como?
## Referências
- Documentação oficial da OCI: link da página relacionada
