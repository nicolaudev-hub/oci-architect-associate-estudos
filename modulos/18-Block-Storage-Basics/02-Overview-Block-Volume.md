# Módulo 18 · Aula 02 — Visão geral do Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
A OCI tem dois tipos de armazenamento em bloco. O Block Volume é persistente, replicado e criptografado: existe de forma independente das instâncias e pode ser anexado, desanexado e movido como um HD externo. O NVMe local fica dentro do servidor físico de alguns shapes. É muito rápido, mas a OCI não protege esses dados de nenhuma forma: a proteção é responsabilidade do cliente.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os dois tipos**

| | Block Volume | NVMe local |
|---|---|---|
| Persistência | Persistente, independente da instância | Não persistente (sobrevive a reboots, mas não ao fim da instância) |
| Durabilidade | 99,99% ao ano, com várias cópias em servidores diferentes e reparo automático | Nenhuma proteção da OCI: sem imagens, sem backups, sem RAID |
| Desempenho | Alto | Latência extremamente baixa, desempenho altíssimo |
| Ideal para | Cenários com recursos de "SAN" (rede de armazenamento) | Big data, OLTP e cargas que precisam do máximo de desempenho |
| Quem protege os dados | A OCI (replicação) | O cliente |

**Block Volume: recursos**
- Tamanho: de 50 GB a 32 TB, em incrementos de 1 GB. Padrão: 1 TB
- Até 32 volumes por instância
- Replicação automática em vários servidores de armazenamento, com reparo automático
- Criptografia em repouso sempre ativa: AES-256 (block volumes, boot volumes e backups)
- Criptografia em trânsito opcional, para attachments paravirtualizados em VMs
- Depois de anexado e conectado, funciona como um disco comum

**Casos de uso**

| Caso | Como |
|---|---|
| Armazenamento persistente | Os dados ficam no volume mesmo sem estar ligado a uma instância, e podem ser movidos entre instâncias |
| Aumentar o armazenamento de uma instância | Anexar mais volumes |
| Escalar a instância | Ao encerrar a instância, manter o boot volume e usá-lo para criar outra com um shape diferente (lembra da demo 13.18?) |

**NVMe local na prática**
- Exemplo: o shape BM.DenseIO2.52 tem 8 discos NVMe locais
- Ver os discos: lsblk → nvme0n1 a nvme7n1  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
No seu lab, um block volume separado seria útil na A1 do GPS: os dados (tiles do mapa, banco) ficam num volume próprio, e o boot volume fica só com o sistema. Se você precisar recriar a VM, é só anexar o volume na nova, sem copiar nada. É a mesma ideia de separar o disco do sistema do disco de dados que você faz nos servidores do estágio.

Sobre custo: o Always Free tem uma cota total de block storage (pelo que eu sei, 200 GB somando os boot volumes e os block volumes). Some os boot volumes que você já tem antes de criar um volume novo, e lembre que o tamanho mínimo de um block volume é 50 GB.

E o comando lsblk é o primeiro passo para trabalhar com qualquer disco no Linux: ele mostra os discos e as partições que existem, montados ou não.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Block Volume: persistente, 99,99% de durabilidade, replicado.
- NVMe local: rápido, mas sem proteção nenhuma da OCI. A responsabilidade é do cliente.
- Tamanho do block volume: de 50 GB a 32 TB, em passos de 1 GB. Padrão: 1 TB.
- Até 32 volumes por instância.
- Criptografia em repouso: sempre, com AES-256.
- Criptografia em trânsito: opcional, para attachments paravirtualizados em VMs.
- Não confunda: Object Storage = 11 noves de durabilidade. Block Volume = 99,99% (4 noves).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre o Block Volume e o NVMe local em persistência e em proteção dos dados?
2. Qual é a durabilidade do Block Volume? E a do Object Storage?
3. Quais são os tamanhos mínimo, máximo e padrão de um block volume?
4. Quantos volumes podem ser anexados a uma instância?
5. Como os block volumes são criptografados em repouso? E em trânsito?
6. Que comando mostra os discos de uma instância Linux?
## Referências
- Documentação oficial da OCI: link da página relacionada
