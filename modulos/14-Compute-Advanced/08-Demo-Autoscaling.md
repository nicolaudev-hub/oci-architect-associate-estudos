# Módulo 14 · Aula 08 — Demo: Autoscaling

> 📅 Data: 2026-12-29 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A demo liga uma política de autoscaling metric-based (por CPU) ao instance pool da demo anterior. Ao estressar a CPU, o pool cresce sozinho de 1 para 2 instâncias. Depois que a carga para e o cooldown de 5 minutos termina, ele volta para 1. No caminho, mostra como trocar a instance configuration de um pool e como ligar um load balancer a ele.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **1. Criar a autoscaling configuration:** Compute → Autoscaling configurations → Create
- Nome: autoscaling-config-demo → compartment → instance pool: instance-pool-demo
- Tipo: metric-based (CPU ou memória) ou schedule-based (horários)

**2. Política da demo**

| Campo | Valor | Significado |
|---|---|---|
| Cooldown | 300 s (padrão) | Tempo mínimo de espera entre duas ações de escala |
| Métrica | CPU utilization | |
| Scale-out rule | > 60% → +1 instância | Quando o pool cresce |
| Scale-in rule | < 20% → −1 instância | Quando o pool diminui |
| Mínimo / máximo | 1 / 3 | Limites do pool |
| Inicial | 1 | Não pode ser 0, porque o mínimo é 1 |

**3. Trocar a instance configuration do pool**
- A instância original foi criada sem chave SSH (de propósito), então não dava para gerar carga nela
- Foi criada uma nova instance configuration (config-demo-ssh), com chave SSH
- Pool → Edit → trocar a instance configuration → Save
- ⚠️ A troca vale só para as instâncias novas. Para aplicar na existente: Detach instance → marcar terminate e replace → o pool cria uma substituta já com a nova configuração

**4. Gerar carga**

    ssh -i ~/.ssh/chave-privada opc@IP
    sudo dnf install stress-ng
    sudo stress-ng --cpu 2

- Pool → Monitoring → a CPU sobe → status "Scaling" → target count: 2 → duas instâncias ✅

**5. Voltar ao normal**
- Para o stress-ng → espera o cooldown de 300 s → "Terminate instances in pool" → volta para 1 instância

**6. Integrar com load balancer:** Pool → aba Networking → attach load balancer
- O backend set do LB passa a acompanhar o pool: instância nova entra, instância removida sai  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que a demo fez exatamente o que comentamos na aula 14.6: scale out acima de 60% e scale in abaixo de 20%, com um intervalo entre os limites, mais um cooldown de 5 minutos. Juntos, eles evitam o flapping.

E veja a "pegadinha" do SSH: a instância original foi criada sem acesso, e a solução não foi consertá-la, foi substituí-la por uma nova com a configuração corrigida. Isso é infraestrutura imutável na prática, e é um ótimo exemplo para contar numa entrevista.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A autoscaling configuration fica ligada a um instance pool.
- Tipos: metric-based (CPU ou memória) ou schedule-based.
- Cooldown = tempo mínimo entre eventos de escala. Padrão: 300 s.
- Scale-out rule = quando adiciona instâncias. Scale-in rule = quando remove.
- O número inicial precisa ficar entre o mínimo e o máximo.
- Mudar a instance configuration de um pool não altera as instâncias que já existem, só as que forem criadas depois.
- Detach com "replace" faz o pool criar uma instância nova no lugar.
- O LB é anexado pela aba Networking do pool, e o backend set é atualizado automaticamente.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os dois tipos de política de autoscaling e o que dispara cada um?
2. O que é o cooldown e qual é o valor padrão?
3. Na demo, por que os limites de scale out (60%) e scale in (20%) são diferentes?
4. O que acontece com as instâncias existentes quando você troca a instance configuration de um pool?
5. Como fazer uma instância antiga do pool passar a usar a nova configuração?
6. Como o load balancer acompanha as instâncias que o autoscaling cria e remove?
## Referências
- Documentação oficial da OCI: link da página relacionada
