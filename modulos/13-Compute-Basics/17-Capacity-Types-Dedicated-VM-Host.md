# Módulo 13 · Aula 17 — Capacity Types: Dedicated VM Host

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Um dedicated VM host é um servidor físico só seu (single tenant), sem outros clientes, onde você cria as suas VMs. Você paga pelo host inteiro desde a criação, e as VMs colocadas nele não são cobradas à parte. Ele serve para dois casos: isolamento exigido por compliance e licenças de software cobradas por servidor físico.
Um dedicated VM host é um servidor físico só seu (single tenant), sem outros clientes, onde você cria as suas VMs. Você paga pelo host inteiro desde a criação, e as VMs colocadas nele não são cobradas à parte. Ele serve para dois casos: isolamento exigido por compliance e licenças de software cobradas por servidor físico.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Como funciona a cobrança**

| O que | Cobrança |
|---|---|
| O dedicated VM host | Cobrado assim que é criado |
| As VMs criadas nele | Não são cobradas individualmente |

**Shape do host**
- O shape do host define quanta capacidade existe e que tipos de VM podem rodar nele
- Algumas OCPUs ficam reservadas para gerenciar as VMs, então as OCPUs cobradas são mais que as OCPUs utilizáveis
- Exemplo: DVH.Standard3.64 → 60 OCPUs e 960 GB de memória utilizáveis
- Exemplo de compatibilidade: DVH.Standard2.52 aceita VMs da série VM.Standard2

**Casos de uso**
- Compliance e exigências regulatórias de isolamento (sem infraestrutura compartilhada)
- Licenças por host, que exigem licenciar o servidor inteiro

**Recursos não suportados nas VMs de um dedicated host**
- Autoscaling
- Capacity reservations
- Instance configurations
- Instance pools
- Burstable instances
- Um tipo de migração (a transcrição diz "remote migration"; provavelmente é "reboot migration", confira no slide)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Resumo dos 4 tipos de capacidade (vale anotar como "par confuso"):

| Tipo | Paga como | Garantia | Ideia-chave |
|---|---|---|---|
| On demand | Preço normal | Nenhuma reserva | O padrão |
| Preemptible | 50% | Pode perder a VM | Barato e instável |
| Capacity reservation | 85% parado, 100% em uso | Capacidade garantida | Reservar antes |
| Dedicated VM host | O host inteiro | Servidor só seu | Isolamento e licenças |

Um detalhe de prova: capacity reservation e dedicated VM host não funcionam juntos (nas duas aulas aparece essa limitação).

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Dedicated VM host = single tenant, sem outros clientes.
- Paga o host desde a criação. As VMs nele não têm cobrança individual.
- OCPUs cobradas > OCPUs utilizáveis, porque parte fica com o gerenciamento.
- O shape do host define a capacidade e as séries de VM aceitas.
- Casos de uso: compliance/isolamento e licenciamento por host.
- Não suporta autoscaling, capacity reservations, instance configurations, instance pools nem burstable.
- Não confunda com bare metal: no bare metal, você usa o servidor inteiro como uma única máquina, sem virtualização da OCI. No dedicated VM host, você cria várias VMs num servidor exclusivo (aula 13.7).


## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é um dedicated VM host e como ele é cobrado?
2. Por que as OCPUs cobradas são mais que as OCPUs utilizáveis?
3. Cite dois casos de uso de um dedicated VM host.
4. Cite três recursos que não são suportados nas VMs de um dedicated host.
5. Qual é a diferença entre um dedicated VM host e uma instância bare metal?
6. Capacity reservation e dedicated VM host podem ser usados juntos?
## Referências
- Documentação oficial da OCI: link da página relacionada
