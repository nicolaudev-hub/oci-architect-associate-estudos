# Módulo 21 · Aula 09 — Replicação do file system

> 📅 Data: 2026-12-30 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
A replicação do File Storage copia, de forma assíncrona e em intervalos regulares (no mínimo a cada 60 minutos), os dados de um file system de origem para um file system de destino, em outro AD ou em outra região. A origem continua em uso normal (ativa), e o destino fica passivo. O destino precisa ser um file system que nunca foi exportado. A primeira cópia é completa (base copy), e as seguintes levam só as mudanças (delta copies), usando snapshots gerenciados pelo próprio serviço.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Características**
- Replicação assíncrona, da origem (ativa) para o destino (passivo)
- Entre ADs da mesma região ou entre regiões
- Réplicas consistentes: a aplicação pode confiar no destino
- Não usa replicação em nível de bloco
- Uma origem pode ser replicada para várias regiões ao mesmo tempo

**As peças da replicação**

| Peça | O que é |
|---|---|
| Source file system | O file system cujos dados são replicados |
| Target file system | O destino. ⚠️ Só pode ser um file system que nunca foi exportado |
| Replication resource | O controle da replicação, ligado à origem. Guarda a configuração, cria os snapshots de replicação e os envia ao destino |
| Replication target resource | Fica no destino. Recebe os snapshots e aplica os dados no target. É criado automaticamente, e a única ação manual possível é apagá-lo, num failover |
| Replication snapshot | Captura as mudanças desde o último snapshot. Gerenciado pelo serviço |
| Replication interval | A frequência da replicação, em minutos. Mínimo: 60 |

**Base copy x delta copy**

| Cópia | Quando | O que leva |
|---|---|---|
| Base copy | A primeira transferência | Todos os dados |
| Delta copy | A cada intervalo, depois da base | Só as mudanças (incremental) |

- Tudo acontece automaticamente, sem intervenção do usuário

**O ciclo de cada delta**

| Estado | Significado |
|---|---|
| Idle | Não está capturando nem aplicando dados |
| Capturing | Capturando as diferenças num snapshot da origem |
| Transferring | Capturando e enviando os dados do snapshot |
| Applying | Gravando os dados do snapshot no file system de destino |

**O processo, passo a passo**
1. O replication resource cria um snapshot de replicação na origem
2. Envia o snapshot ao replication target resource
3. O target resource grava os dados no file system de destino
4. O snapshot fica na origem e no destino até o próximo intervalo, quando é apagado e um novo é criado
5. O ciclo se repete enquanto a replicação estiver ativa

**Caso de uso:** recuperação de desastres, proteção contra falhas de uma região inteira e requisitos de compliance (ex.: um cliente do Oracle E-Business Suite em Phoenix com o site de recuperação em Ashburn)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O intervalo de replicação define um conceito importante de recuperação de desastres: o RPO (Recovery Point Objective), ou seja, quanto de dados você aceita perder. Com um intervalo de 60 minutos, num desastre você pode perder até cerca de uma hora de mudanças. Se a empresa não aceita perder mais de 15 minutos, essa solução não serve sozinha.

Comparando com os outros serviços:
- A replicação do Block Volume é contínua (19.12), com um RPO bem menor.
- A do File Storage é por intervalos de no mínimo 60 minutos.
- A do Object Storage é assíncrona, objeto por objeto (17.2).

Esse tipo de comparação (e a sigla RPO, junto com o RTO, que é o tempo para voltar a funcionar) aparece muito em entrevistas de cloud.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Assíncrona, com a origem ativa e o destino passivo.
- Entre ADs ou entre regiões. Uma origem pode ter vários destinos ao mesmo tempo.
- Não é replicação em nível de bloco.
- O target precisa ser um file system nunca exportado (lembra do tipo "replication" na criação, 20.4?).
- Intervalo mínimo: 60 minutos.
- Base copy = a primeira, completa. Delta copy = as seguintes, incrementais.
- Ciclo: idle → capturing → transferring → applying.
- O replication target resource é criado sozinho, e só pode ser apagado (num failover).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. A replicação do File Storage é síncrona ou assíncrona? A origem pode ser usada durante a replicação?
2. Que exigência o file system de destino precisa cumprir?
3. Qual é a diferença entre o replication resource e o replication target resource?
4. Qual é o intervalo mínimo de replicação?
5. Qual é a diferença entre a base copy e as delta copies?
6. Quais são os quatro estados do ciclo de delta?
## Referências
- Documentação oficial da OCI: link da página relacionada
