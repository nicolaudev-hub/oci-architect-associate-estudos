# Módulo 13 · Aula 13 — Capacity Types: Preemptible Instances

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Uma instância preemptible é igual a uma on demand, com uma diferença: a OCI pode encerrá-la a qualquer momento se precisar da capacidade para outros clientes. Em troca, ela custa sempre 50% menos. Por isso, só serve para cargas curtas e que suportam interrupção, como jobs em lote.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que é**
- Roda na capacidade on demand que não está sendo usada
- Se a demanda por instâncias on demand aumentar, a OCI recupera essa capacidade e encerra (termina) a instância preemptible
- Preço: sempre 50% mais barato que o on demand

**Aviso antes de encerrar**
- A OCI envia um aviso pelo Events Service
- O evento "instance preemption action" chega cerca de 30 segundos antes do encerramento começar

**Limitações**

| Restrição | Detalhe |
|---|---|
| Edição | Depois de criada, só o nome pode ser mudado |
| Shape | Não dá para mudar o shape depois do launch |
| Conversão | Não dá para transformar uma preemptible em on demand |
| Bare metal | Não é suportado: só VM |
| Instance configurations | Não pode ser usada para criar uma |
| Instance pools | Não pode fazer parte de um |

**Como criar**
- Mesma tela das instâncias on demand
- Em Placement → Capacity type → Preemptible capacity

**Caso de uso típico:** jobs em lote (batch), como codificação de vídeo. São tarefas que podem ser interrompidas e recomeçadas.
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
A lógica da preemptible é a mesma de uma pergunta clássica de DevOps: a sua aplicação aguenta perder uma máquina de repente? Se o job salva o progresso aos poucos (checkpoints) e pode recomeçar de onde parou, ele combina com capacidade barata e instável. Na AWS, o equivalente são as Spot Instances, então esse conceito vai voltar quando você estudar a AWS em fevereiro.

No seu lab, uma preemptible não faz sentido para o GPS, que precisa ficar no ar. Faria sentido para algo como processar os tiles do mapa do Sudeste (trabalho pesado, feito uma vez e que pode ser refeito).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Desconto: sempre 50% sobre o on demand.
- O aviso de encerramento chega pelo Events Service, cerca de 30 segundos antes.
- Não suporta bare metal, instance configurations nem instance pools.
- Depois de criada, só o nome muda: não dá para mudar o shape nem converter para on demand.
- Não serve para cargas longas ou críticas.
- Onde se escolhe: Placement → Capacity type.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre uma instância preemptible e uma on demand?
2. Qual é o desconto da preemptible?
3. Como e com quanta antecedência a OCI avisa que vai encerrar uma preemptible?
4. Cite três coisas que a preemptible não suporta.
5. O que pode ser editado numa preemptible depois de criada?
6. Dê um exemplo de carga que combina com preemptible e um que não combina.
## Referências
- Documentação oficial da OCI: link da página relacionada
