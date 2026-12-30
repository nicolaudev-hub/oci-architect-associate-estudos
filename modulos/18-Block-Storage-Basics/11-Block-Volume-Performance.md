# Módulo 18 · Aula 11 — Desempenho do Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
O desempenho de um block volume é definido pelos VPUs (Volume Performance Units) comprados por GB. São quatro níveis: Lower Cost (0 VPU), Balanced (10, o padrão), Higher Performance (20) e Ultra High Performance (30 a 120). Em cada nível, o IOPS e o throughput crescem com o tamanho do volume, até um máximo por volume. O nível pode ser escolhido na criação e mudado a qualquer momento depois.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- A infraestrutura é baseada em NVMe, com desempenho consistente, flexível e elástico
- Padrão: Balanced
- Pode ser mudado na criação ou a qualquer momento depois (pelo slider ou pelo controle de VPUs)

**Os 4 níveis** (a tabela mais importante do módulo)

| | Lower Cost | Balanced | Higher Performance | Ultra High Performance |
|---|---|---|---|---|
| VPUs por GB | 0 (paga só o armazenamento) | 10 | 20 | 30 a 120 |
| IOPS por GB | 2 | 60 | 75 | 90 a 225 |
| IOPS máximo por volume | 3.000 | 25.000 | 50.000 | O mais alto |
| Throughput por GB | 240 KB/s | 480 KB/s | 600 KB/s | Até 1.800 KB/s |
| Throughput máximo por volume | 480 MB/s | 480 MB/s | 680 MB/s | 2.680 MB/s |
| Block volumes | ✅ | ✅ | ✅ | ✅ |
| Boot volumes | ❌ | ✅ (o padrão) | ✅ | ❌ |
| Indicado para | Cargas de throughput: streaming, processamento de logs, data warehouse | A maioria das cargas | Cargas de I/O alto | As cargas com mais I/O |

**Exemplo de conta**
- Volume de 100 GB no Balanced: 100 × 60 = 6.000 IOPS
- Volume de 1 TB no Balanced: 1.024 × 60 ≈ 61.000 → mas o máximo por volume é 25.000 IOPS
- Por isso, na demo 18.6, aumentar o volume além de certo ponto não melhorava mais o desempenho
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Esses números ajudam a decidir o desenho do GPS na A1. Por exemplo:
- Banco de dados ou tiles acessados o tempo todo → Balanced dá conta (um volume de 50 GB tem 3.000 IOPS).
- Backups locais ou logs antigos, que só são gravados em sequência → Lower Cost é mais barato e suficiente.

Uma pergunta de entrevista comum: "o banco está lento, o que você verificaria no disco?". Uma boa resposta inclui olhar o IOPS e o throughput (com iostat -x no Linux), comparar com o limite do volume e, se estiver no teto, aumentar o volume ou os VPUs, em vez de trocar logo a VM.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- 4 níveis: Lower Cost (0 VPU), Balanced (10), Higher Performance (20), Ultra High Performance (30 a 120).
- Padrão: Balanced, para block e boot volumes.
- Lower Cost e Ultra High: só para block volumes, não para boot volumes.
- Lower Cost: 2 IOPS/GB, até 3.000. Sem custo extra de VPU.
- Balanced: 60 IOPS/GB, até 25.000.
- Higher: 75 IOPS/GB, até 50.000.
- Ultra High: de 90 a 225 IOPS/GB, até 2.680 MB/s.
- Mnemônico dos VPUs: 0 → 10 → 20 → 30-120.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os quatro níveis de desempenho, e quantos VPUs por GB cada um tem?
2. Qual é o nível padrão para block e boot volumes?
3. Quais níveis não podem ser usados em boot volumes?
4. Quantos IOPS tem um volume de 200 GB no Balanced? E no Lower Cost?
5. Por que um volume de 2 TB no Balanced não tem mais IOPS que um de 1 TB?
6. Para que tipo de carga o Lower Cost é indicado?
## Referências
- Documentação oficial da OCI: link da página relacionada
