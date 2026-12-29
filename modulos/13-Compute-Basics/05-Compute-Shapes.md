# Módulo 13 · Aula 05 — Compute Shapes

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O shape define os recursos da instância (OCPUs, memória e outros), e existem shapes com processadores AMD, Intel e ARM. A grande divisão é entre fixo e flexível: no fixo, a quantidade de OCPUs e de memória já vem definida. No flexível, você escolhe as duas, ajustando a VM à sua carga de trabalho e pagando só pelo que usa.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Processadores disponíveis:** AMD, Intel e ARM.

**Fixo × flexível**

| | Shape fixo | Shape flexível |
|---|---|---|
| OCPUs e memória | Já vêm definidas, sem personalização | Você escolhe as duas |
| Tipo de instância | Bare metal ou VM | Só VM |

**O que acompanha as OCPUs no shape flexível:** a banda de rede e o número de VNICs crescem na mesma proporção que o número de OCPUs.

**Benefício do flexível:** montar VMs do tamanho certo para a carga de trabalho, otimizando o desempenho e reduzindo o custo.

**O exemplo da aula: VM.Standard3.Flex (Intel)**
- De 1 a 32 OCPUs
- Até 64 GB de memória por OCPU
- Com 4 OCPUs → até 4 × 64 = 256 GB de memória

**Como ler o nome de um shape** (fora da aula, mas ajuda muito)

    VM . Standard . A1 . Flex
    │      │        │     └── Flex = flexível
    │      │        └── A = Ampere (ARM) · E = AMD · número sozinho (ex.: 3) = Intel
    │      └── a família (Standard = uso geral)
    └── VM = máquina virtual · BM = bare metal  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
As suas VMs são exemplos dos dois tipos:
- A1 → VM.Standard.A1.Flex: flexível, ARM (Ampere). Foi por isso que você pôde escolher 4 OCPUs e 24 GB.
- E2 → VM.Standard.E2.1.Micro: fixo, AMD. O tamanho vem pronto (1 OCPU e 1 GB), sem escolha.

E a regra da banda proporcional às OCPUs explica um detalhe prático: se o GPS na A1 um dia precisar de mais banda de rede, aumentar as OCPUs também aumenta a banda.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Shapes com AMD, Intel e ARM.
- Fixo → bare metal ou VM. Flexível → só VM.
- No flexível, você escolhe as OCPUs e a memória.
- A banda de rede e o número de VNICs são proporcionais às OCPUs.
- Benefício do flexível: desempenho otimizado e custo menor.
- VM.Standard3.Flex: de 1 a 32 OCPUs, até 64 GB por OCPU.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais tipos de processador os shapes da OCI usam?
2. Qual é a diferença entre um shape fixo e um flexível?
3. Dá para criar uma instância bare metal com um shape flexível?
4. O que cresce junto com o número de OCPUs num shape flexível?
5. No VM.Standard3.Flex, qual é a memória máxima com 4 OCPUs? Por quê?
6. Leia o nome VM.Standard.A1.Flex: o que significa cada parte?
## Referências
- Documentação oficial da OCI: link da página relacionada
