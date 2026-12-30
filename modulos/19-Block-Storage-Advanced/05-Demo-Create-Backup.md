# Módulo 19 · Aula 05 — Demo: criar um backup de Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A demo cria um backup manual de um boot volume. O caminho é simples: escolher o volume, dar um nome que lembre o motivo do backup e escolher o tipo (incremental ou full). Depois de pronto, o backup mostra duas medidas diferentes: o tamanho do volume (só referência) e o tamanho do backup, que é o que realmente ocupa espaço (e custa) no Object Storage.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Onde iniciar o backup**

| Caminho | Como |
|---|---|
| Pela instância | Attached block volumes ou Boot volume → o volume |
| Pela lista de volumes | Storage → Block Volumes (ou Boot Volumes) → Actions → Create manual backup |
| Pelos detalhes do volume | Aba Backups → Create boot volume backup (ou block volume backup) |

- A demo usou um boot volume, porque os block volumes estavam vazios

**2. Configurar**
- Nome: algo que lembre o motivo (uma mudança, um requisito de compliance). Na demo: demo-backup
- Tipo: full ou incremental. Pode deixar incremental: se for o primeiro backup, a OCI faz um full automaticamente
- Create

**3. Conferir:** quando termina, o estado muda para Available

| Campo | Significado |
|---|---|
| Backup source | O volume de origem |
| Region | A região do backup |
| Backup type | Full ou incremental |
| Backup size | O que realmente fica guardado no Object Storage (e é cobrado) |
| Volume size | O tamanho do volume de origem, só como referência |
| Source type | Manual (ou policy) |
| Expiration | Sem data: backups manuais não expiram sozinhos |

- Actions: ver os detalhes, renomear e outras operações (restaurar, copiar para outra região), nas próximas demos
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Um hábito de DevOps que a demo sugere: fazer um backup manual antes de qualquer mudança arriscada, com um nome que diga o motivo (por exemplo, "antes-migracao-gps-docker"). Se a mudança der errado, você restaura o disco inteiro em minutos. Isso vale muito para a migração do GPS para a A1.

Só não esqueça: backups manuais não expiram. Num lab com limite de backups gratuitos, apague os antigos quando não precisar mais deles, senão eles vão ocupando a cota.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Backup manual: pela instância, pela lista de volumes ou pela aba Backups do volume.
- Tipos: full ou incremental. O primeiro incremental vira full automaticamente.
- Backup size = o que é cobrado. Volume size = só referência.
- Backups manuais não têm data de expiração: ficam até você apagá-los.
- Estado Available = backup pronto.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por quais caminhos do console dá para criar um backup manual?
2. Por que a demo deixou o tipo como incremental, mesmo sendo o primeiro backup?
3. Qual é a diferença entre o backup size e o volume size?
4. Um backup manual tem data de expiração?
5. Que estado indica que o backup está pronto?
## Referências
- Documentação oficial da OCI: link da página relacionada
