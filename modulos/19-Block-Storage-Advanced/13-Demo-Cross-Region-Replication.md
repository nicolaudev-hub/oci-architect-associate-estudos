# Módulo 19 · Aula 13 — Demo: replicação entre regiões

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo replica um boot volume de Phoenix para Ashburn e depois ativa a réplica. A replicação é configurada numa única seção do volume, "Cross AD or Region Replication": se o destino for a mesma região, você escolhe outro AD. Se for outra região, escolhe a região e o AD de lá. A réplica não pode ser usada diretamente: ativá-la cria um volume novo, como um clone.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Ativar a replicação:** Storage → Boot Volumes → volume → Edit → seção Cross AD or Region Replication → ativar

| Destino escolhido | O que acontece |
|---|---|
| A mesma região (Phoenix) | Escolhe outro AD (AD 2 ou AD 3): replicação entre ADs |
| Outra região (Ashburn) | Escolhe a região e um AD de lá (AD 3): replicação entre regiões |

- Nome da réplica: o mesmo + "from-phoenix"
- Aviso de custo: entre regiões, paga a transferência de rede + o volume replicado. Dentro da região, só o volume replicado → confirmar → Update
- A página do volume passa a mostrar a região e o AD de destino

**2. Conferir no destino:** mudar para Ashburn → Storage → Block Volume Replicas → Boot Volume Replicas
- Estado Provisioning (a sincronização inicial pode demorar) → Available
- Detalhes: volume de origem, região de origem e a hora da última sincronização (atualizada com frequência, porque a replicação é contínua)

**3. Ativar a réplica:** réplica → Activate
- Nome: replica-from-phoenix-replication
- A ativação funciona como um clone da réplica: a réplica em si não pode ser usada
- Parâmetros: os padrões ou personalizados (desempenho e até uma nova replicação), como na criação, na restauração ou no clone
- Activate replica → Activating → Available em cerca de 30 segundos
- O volume ativado aparece em "Activated volumes" e na lista de boot volumes da região de destino
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O fluxo de "ativar a réplica" é exatamente o que uma empresa faria num plano de recuperação de desastres:
1. A região principal fica indisponível.
2. Na região secundária, ativam a réplica do boot volume → volume novo.
3. Criam uma instância a partir desse volume.
4. Apontam o DNS para a nova instância (a steering policy de failover do módulo 10 automatiza essa troca).

Isso costuma ser escrito num "runbook" de DR, e testado de vez em quando. É um ótimo exemplo de como os módulos do curso se encaixam numa arquitetura real.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A mesma configuração (Cross AD or Region Replication) serve para replicar entre ADs ou entre regiões.
- Mesma região → escolhe outro AD. Outra região → escolhe a região e um AD.
- Custo entre regiões: volume replicado + transferência de rede. Dentro da região: só o volume replicado.
- As réplicas ficam em Storage → Block Volume Replicas (boot e block separados).
- A réplica é atualizada continuamente.
- Para usar: Activate, que cria um volume novo (clone da réplica), em menos de 1 minuto.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que seção do volume configura a replicação, tanto entre ADs quanto entre regiões?
2. O que muda na configuração se o destino for a mesma região?
3. Quais são os custos da replicação entre regiões? E dentro da mesma região?
4. Onde ficam as réplicas no console da região de destino?
5. Por que é preciso ativar a réplica, e o que a ativação cria?
6. Quais seriam os passos para usar a réplica num desastre?
## Referências
- Documentação oficial da OCI: link da página relacionada
