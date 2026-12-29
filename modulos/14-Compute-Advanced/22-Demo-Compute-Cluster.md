# Módulo 14 · Aula 22 — Demo: criar um Compute Cluster

> 📅 Data: 2026-12-29 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
Um compute cluster é um grupo de instâncias bare metal ligadas por uma rede RDMA, que é de altíssima velocidade e latência muito baixa, usada em HPC e no treino de IA com GPUs. Você cria o cluster vazio e vai adicionando instâncias uma a uma. Elas são gerenciadas individualmente e podem ser de tipos diferentes. Como são máquinas físicas que precisam ficar perto umas das outras, uma instância existente não pode entrar no cluster: ela precisa ser criada já dentro dele.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar o cluster:** Compute → Compute clusters → Create compute cluster
- Nome: demo → availability domain → (tags opcionais) → Submit
- Resultado: um grupo de rede RDMA vazio

**2. Adicionar uma instância:** Attach instance
- ⚠️ Abre a tela de criação de instância: não dá para trazer uma instância existente
- Nome: demo-node01 → placement e capacity type já vêm preenchidos
- Shape: só aparecem como compatíveis os shapes com interface RDMA, e nem todos estão disponíveis em todos os ADs. Na demo, só havia o BM.Optimized3
- Rede, chave SSH e armazenamento como sempre → Create

**3. Gerenciar**
- Compute clusters → o cluster → attached instances
- Actions → terminar a instância e removê-la do cluster

**Compute cluster x cluster network (próxima aula)**

| | Compute cluster | Cluster network |
|---|---|---|
| Gerenciamento | Instâncias individuais | Em grupo, como um instance pool |
| Tipos de instância | Podem ser diferentes | Todas iguais (a partir de uma instance configuration) |
| Como cresce | Você adiciona instância por instância | Mudando o tamanho do pool |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
RDMA (Remote Direct Memory Access) permite que uma máquina leia e escreva na memória de outra sem passar pelo sistema operacional, o que derruba a latência. É o que permite que centenas de GPUs treinem um único modelo de IA como se fossem uma máquina só. Não é algo para o Always Free (são shapes bare metal caros), mas vale saber o conceito, porque infraestrutura para IA é uma área que está crescendo muito no mercado de cloud.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Compute cluster = grupo de rede RDMA, criado vazio.
- As instâncias são gerenciadas individualmente e podem ser de tipos diferentes.
- Uma instância existente não pode ser adicionada: o Attach instance cria uma nova.
- Só shapes bare metal com RDMA (HPC, otimizados, GPU) são compatíveis, e a disponibilidade varia por AD.
- O cluster fica num AD (as máquinas físicas precisam ficar próximas).
- Para remover: terminar a instância pelo cluster.
- Ligação com a aula 13.6: os shapes de GPU com RDMA são usados em clusters com mais de 500 GPUs.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é um compute cluster, e para que tipo de carga ele serve?
2. Por que não dá para adicionar uma instância existente a um compute cluster?
3. Que tipo de shape pode fazer parte de um compute cluster?
4. As instâncias de um compute cluster precisam ser todas iguais?
5. Qual é a diferença entre um compute cluster e uma cluster network?
## Referências
- Documentação oficial da OCI: link da página relacionada
