# Módulo 13 · Aula 06 — GPU Shapes

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Os shapes de GPU servem para cargas aceleradas por hardware: em vez de deixar tudo para a CPU, a aplicação manda certas tarefas para uma placa de vídeo (GPU), que faz esse trabalho muito mais rápido. A OCI oferece instâncias bare metal e VM com GPUs NVIDIA, usadas em gráficos e vídeo, treinamento de IA e computação de alto desempenho (HPC).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Aceleração por hardware:** a aplicação transfere certas tarefas para um hardware especializado (aqui, a GPU) para executá-las mais rápido.

**GPUs NVIDIA citadas:** A100, A10, V100 e P100.

**Casos de uso**
- Gráficos e vídeo comuns
- Treinamento de IA mais pesado
- HPC (High Performance Computing, computação de alto desempenho)

**Cluster networking**
- A rede de cluster da Oracle, baseada em RDMA, tem latência ultrabaixa, na casa dos microssegundos
- Permite montar clusters com mais de 500 GPUs, sem perder desempenho
- Alguns shapes de GPU bare metal suportam essa rede de cluster

(RDMA = Remote Direct Memory Access: uma máquina acessa a memória de outra diretamente, sem passar pelo processador, o que reduz muito a latência.)

**VM × bare metal**

| Tipo | GPUs NVIDIA disponíveis |
|---|---|
| VM | Arquiteturas Ampere, Volta e Pascal |
| Bare metal | Vários modelos, alguns com suporte a cluster networking |

Os shapes de GPU também têm CPUs Intel ou AMD, junto com as placas NVIDIA.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Cuidado com o nome "Ampere": aqui ele aparece duas vezes com sentidos diferentes, e isso pode confundir na prova:
- Ampere da NVIDIA → uma arquitetura de GPU (a da A100 e da A10)
- Ampere da sua A1 → a Ampere Computing, fabricante de processadores ARM

São empresas e produtos completamente diferentes. Se uma questão falar de GPU, é a da NVIDIA. Se falar de shape A1, é o processador ARM.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Shapes de GPU = cargas aceleradas por hardware.
- GPUs NVIDIA, em VM e em bare metal.
- Casos de uso: gráficos e vídeo, treinamento de IA e HPC.
- Cluster networking com RDMA = latência de microssegundos, com mais de 500 GPUs por cluster.
- Cluster networking só em alguns shapes bare metal de GPU.
- GPUs nas VMs: Ampere, Volta e Pascal.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que significa aceleração por hardware?
2. Cite três casos de uso dos shapes de GPU.
3. O que é o cluster networking da OCI, e quantas GPUs um cluster pode ter?
4. Quais arquiteturas de GPU NVIDIA estão disponíveis nas VMs?
5. Qual é a diferença entre a "Ampere" das GPUs NVIDIA e a "Ampere" do seu shape A1?
## Referências
- Documentação oficial da OCI: link da página relacionada
