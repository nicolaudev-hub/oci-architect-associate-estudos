# Módulo 14 · Aula 06 — Compute Autoscaling

> 📅 Data: 2026-12-29 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
O autoscaling da OCI é a escalabilidade horizontal automática e se apoia em três peças. A instance configuration é o molde da instância. O instance pool é o grupo de instâncias criadas a partir desse molde. A autoscaling configuration é a regra que aumenta ou diminui o número de instâncias do pool, por métrica (CPU ou memória) ou por horário.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Instance configuration (o molde)**
- Template com as configurações usadas para criar instâncias
- Serve para criar instâncias num instance pool ou instâncias avulsas
- Pode ser criada a partir de uma instância existente ou de uma lista de configurações
- Inclui: imagem do sistema, metadados, shape, VNICs, armazenamento e subnet
- ⚠️ Não inclui o conteúdo dos block volumes anexados
- Não pode ser editada: para mudar, crie uma nova instance configuration

**2. Instance pool (o grupo)**
- Cria e gerencia várias instâncias como um grupo, dentro de uma mesma região
- As instâncias podem ficar em ADs diferentes e atrás de um load balancer
- Uma instance configuration pode ser usada por vários pools, mas cada pool tem só uma instance configuration
- Depois de criado, você pode: mudar o tamanho do pool, adicionar ou remover instâncias existentes, anexar ou desanexar load balancers

**3. Autoscaling configuration (a regra)**

| Tipo | Gatilho | Benefício |
|---|---|---|
| Metric-based | Uma métrica de desempenho (CPU ou memória) atinge ou passa de um limite | Desempenho estável nos picos e custo menor quando a demanda cai |
| Schedule-based | Horários que você agenda | Útil para picos previsíveis (horário comercial, fim de mês) |

**Os 4 passos**
1. Criar a instance configuration
2. Criar o instance pool a partir dela
3. Configurar o pool (tamanho, instâncias, load balancer)
4. Criar a política de autoscaling

**Exemplo do slide**
- Tamanho inicial: 2 instâncias. Mínimo: 1. Máximo: 4
- Scale out: +2 instâncias se a CPU ou a memória passar de 70%
- Scale in: −2 instâncias quando o uso cair
- No pico: o pool vai de 2 para 4 instâncias  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Uma dica de DevOps que o slide não mostra: na vida real, o limite de scale out e o de scale in costumam ser diferentes (por exemplo, scale out acima de 70% e scale in abaixo de 30%). Se os dois forem 70%, o pool pode ficar "oscilando": sobe, a carga se divide, cai abaixo de 70%, ele remove instâncias, a carga volta a passar de 70%... Esse efeito se chama flapping, e o intervalo entre os limites evita isso. Também existe o cooldown, um tempo de espera mínimo entre duas ações de escala.

Na AWS, o equivalente é: launch template (instance configuration) → Auto Scaling Group (instance pool + regras). O conceito é o mesmo, então vale fixar bem aqui.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Ordem: instance configuration → instance pool → autoscaling configuration.
- A instance configuration não guarda o conteúdo dos block volumes.
- Para mudar uma instance configuration, crie outra (ela não é editável).
- 1 pool = 1 instance configuration. 1 instance configuration = vários pools.
- O pool é regional, e as instâncias podem ficar em ADs diferentes.
- Dois tipos de política: metric-based e schedule-based.
- Lembretes: preemptible não pode ser usada em instance configurations nem pools (13.13), e dedicated VM host não suporta autoscaling nem pools (13.17).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as três peças do autoscaling na OCI e qual é o papel de cada uma?
2. O que a instance configuration inclui, e o que ela não inclui?
3. Como mudar uma instance configuration existente?
4. Um instance pool pode ter mais de uma instance configuration? E o contrário?
5. Qual é a diferença entre autoscaling metric-based e schedule-based? Dê um exemplo de cada.
6. No exemplo do slide (inicial 2, mínimo 1, máximo 4, ±2 instâncias), quantas instâncias o pool terá depois de um scale out?
## Referências
- Documentação oficial da OCI: link da página relacionada
