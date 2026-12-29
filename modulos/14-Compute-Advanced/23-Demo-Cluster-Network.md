# Módulo 14 · Aula 23 — Demo: criar uma Cluster Network

> 📅 Data: 2026-12-29 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A cluster network é a rede RDMA de alto desempenho construída sobre um instance pool. As instâncias são todas iguais, criadas a partir de uma instance configuration, e gerenciadas em grupo: você aumenta ou diminui o cluster mudando o tamanho do pool. Para gerenciar as instâncias individualmente ou misturar tipos diferentes, o certo é usar um compute cluster (aula 14.22).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar a instance configuration:** Compute → Instance configurations → Create
- Nome: instance-config-cluster → compartment da configuração e compartment onde as instâncias serão criadas
- Placement: AD + on demand
- Imagem: Marketplace → "HPC" → Oracle Linux - HPC Cluster Networking Image → aceitar os termos do parceiro
- Shape: o compatível disponível no AD (BM.Optimized3.36, bare metal)
- Rede: demovcn + subnet pública + chave pública → Create

**2. Criar a cluster network:** Cluster networks → Create cluster network
- Nome: cluster-network-demo → AD 1 → VCN e subnet
- Pool: nome demo-cluster, 1 pool com 1 instância, usando a instance-config-cluster
- Create → status provisioning

**3. Acompanhar** (demora, porque são servidores bare metal)
- Work requests → cria a reserva de rede do cluster → cria o pool → cria as instâncias
- Instance pools → o pool aparece → Running → Created instances → a primeira instância

**4. Crescer o cluster:** Edit no pool → mudar o número de instâncias

**O que dá para fazer numa cluster network**
- A maior parte das operações do pool é gerenciada pela própria cluster network
- Você ainda pode: mudar o tamanho do pool, trocar a instance configuration usada nas próximas instâncias, monitorar o pool e adicionar tags

**Compute cluster x cluster network**

| | Compute cluster | Cluster network |
|---|---|---|
| Base | Grupo RDMA vazio | Instance pool + instance configuration |
| Instâncias | Gerenciadas uma a uma | Gerenciadas em grupo |
| Tipos de instância | Podem ser diferentes | Todas iguais |
| Como cresce | Attach instance (cria uma nova) | Mudando o tamanho do pool |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare como as peças do módulo se repetem: a mesma instance configuration + instance pool do autoscaling (aulas 14.6 a 14.8) aparece aqui como base de um cluster de HPC. Entender o padrão "molde → grupo → regra" é o que permite reconhecer o serviço novo rapidamente, na prova e na vida real.

Na prova, a diferença entre compute cluster e cluster network é uma dupla clássica. Coloque na sua lista de pares confusos:
- "Gerenciar individualmente" ou "tipos diferentes" → compute cluster
- "Instance pool" ou "instâncias iguais" → cluster network
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Cluster network = RDMA + instance pool.
- Ordem: instance configuration → cluster network (que cria o pool).
- Todas as instâncias são iguais, criadas pela instance configuration.
- Instâncias independentes ou de tipos diferentes → use um compute cluster.
- Na cluster network, você pode mudar o tamanho do pool, trocar a instance configuration, monitorar e adicionar tags.
- A demo usou a imagem do Marketplace "Oracle Linux - HPC Cluster Networking Image" e um shape bare metal com RDMA.
- A criação é demorada (bare metal).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Sobre qual recurso a cluster network é construída?
2. Qual é a ordem dos passos para criar uma cluster network?
3. O que você ainda pode mudar no pool de uma cluster network?
4. Quando usar um compute cluster em vez de uma cluster network?
5. Como aumentar o número de instâncias de uma cluster network?
## Referências
- Documentação oficial da OCI: link da página relacionada
