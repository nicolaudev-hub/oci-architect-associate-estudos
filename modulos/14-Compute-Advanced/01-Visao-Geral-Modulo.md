# Módulo 14 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-29 · ⏱️ Duração: 1 min

## Resumo em 3 linhas
O módulo 14 aprofunda o Compute em três frentes: escalabilidade (vertical e horizontal, com autoscaling), gerenciamento e operação das instâncias (OS Management, Run Command, console connection, manutenção da infraestrutura) e tipos especiais de instância (burstable, shielded, clusters e confidential computing).

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os dois tipos de escalabilidade**

| Tipo | O que faz | Analogia |
|---|---|---|
| Vertical (scale up/down) | Aumenta ou diminui a mesma máquina (mais OCPUs, mais memória) | Trocar o carro por um maior |
| Horizontal (scale out/in) | Adiciona ou remove máquinas iguais | Colocar mais carros na frota |

- O autoscaling é a escalabilidade horizontal automática: cria ou remove instâncias de acordo com a carga

**Mapa do módulo**
- Escalabilidade: burstable instances, vertical scaling, autoscaling e instance pools
- Gerenciamento: Oracle Cloud Agent, OS Management Hub (atualizações e patches), Run Command (rodar comandos remotamente)
- Acesso de emergência: instance console connection
- Operação: infrastructure maintenance
- Segurança e desempenho: shielded instances, compute clusters, cluster networks, confidential computing
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Escalabilidade vertical × horizontal é uma das perguntas mais comuns em entrevistas de cloud e DevOps. Uma boa resposta:
- A vertical é simples, mas tem limite (o tamanho máximo do shape) e normalmente exige reiniciar a máquina.
- A horizontal escala muito mais e dá alta disponibilidade, mas exige que a aplicação seja stateless e fique atrás de um load balancer (módulo 9).

É exatamente o caminho do GPS: hoje ele roda numa VM só. Para escalar na horizontal no futuro, ele precisaria estar em contêineres, sem estado guardado na máquina.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Vertical = a mesma instância fica maior ou menor. Horizontal = mais ou menos instâncias.
- Autoscaling é horizontal, e funciona em cima de instance pools.
- Lembrete da aula 13.17: dedicated VM hosts não suportam autoscaling, instance pools nem burstable.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre escalabilidade vertical e horizontal?
2. O autoscaling é vertical ou horizontal?
3. Cite uma vantagem e uma limitação da escalabilidade vertical.
4. O que a aplicação precisa ter para escalar bem na horizontal?
## Referências
- Documentação oficial da OCI: link da página relacionada
