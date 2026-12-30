# Módulo 19 · Aula 06 — Demo: criar uma backup policy e definir a agenda

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo cria duas backup policies personalizadas: uma duplicando a Silver da Oracle (e mudando a retenção e a região de cópia) e outra do zero, com um schedule próprio. Depois, aplica uma delas a um boot volume. Os backups automáticos aparecem com o nome "autobackup", a policy de origem e uma data de expiração. Para um backup que nunca expira, é preciso fazê-lo manualmente.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| 
**1. Ver as policies:** Storage → Backup Policies
- As três da Oracle (Bronze, Silver, Gold). Em cada uma, a aba Schedules mostra o tipo, o backup type, o horário de início e a retenção

**2. Duplicar uma policy da Oracle:** Silver → Actions → Duplicate → nome: demo-duplicated → compartment
- Cross-region copy target: copia os backups para outra região. ⚠️ Só existe em policies personalizadas
- Depois de duplicada: Edit → cross-region target: Ashburn → confirmar o aviso de custo extra (armazenamento e rede) → Update
- Aba Schedules → editar o schedule anual → retenção de 5 anos → 3 anos → Update

**3. Criar uma policy do zero:** Create backup policy → nome: demo-from-scratch → (opcional) região de cópia: Ashburn
- Começa sem nenhum schedule. Para adicionar: tipo (diário, semanal...), horário, retenção (ex.: 6 dias), tipo de backup (incremental ou full), fuso horário → Add schedule

**4. Aplicar a policy ao volume:** boot volume → Edit → Backup policies → escolher demo-duplicated → confirmar o aviso → Update
- O volume passa a ter backups agendados

**5. Um dia depois:** aba Backups do volume

| Campo | Backup agendado | Backup manual (19.5) |
|---|---|---|
| Nome | Começa com "autobackup" + a data | O nome que você deu |
| Origem | O nome da policy | — |
| Source type | Scheduled | Manual |
| Expiração | Sim, conforme a retenção | Não expira |

**As 3 formas de ter uma policy**

| Forma | Pode mudar? | Cópia para outra região? |
|---|---|---|
| Policy da Oracle (Bronze, Silver, Gold) | Não | Não |
| Duplicada de uma da Oracle | Sim (os schedules e a retenção) | Sim |
| Criada do zero | Sim | Sim |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Este é o momento de montar a policy do lab, pensando no limite gratuito:
- Criar do zero, com um schedule semanal, incremental, retenção de 4 semanas, num horário de madrugada (no fuso de São Paulo).
- Sem cópia para outra região (para não pagar armazenamento e rede extra).
- Aplicar ao boot volume da A1.

Assim, você tem até 4 backups automáticos e sempre um backup manual "de segurança" antes das mudanças grandes. Confira se esse total (4 automáticos + os manuais) fica dentro do limite gratuito de backups.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- As backup policies ficam em Storage → Backup Policies.
- As policies da Oracle não podem ser editadas, mas podem ser duplicadas.
- Cross-region copy target: só em policies personalizadas, com custo extra de armazenamento e rede.
- Uma policy tem um ou mais schedules (frequência, horário, retenção, tipo e fuso horário).
- A policy é aplicada pelo Edit do volume.
- Backups agendados: nome "autobackup", source type Scheduled, com expiração.
- Backups manuais não expiram.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde ficam as backup policies, e quais vêm prontas da Oracle?
2. Como ter uma versão modificada da policy Silver?
3. O que é o cross-region copy target, e em que tipo de policy ele existe?
4. O que um schedule define?
5. Como aplicar uma policy a um volume?
6. Qual é a diferença entre um backup agendado e um manual em relação à expiração?
## Referências
- Documentação oficial da OCI: link da página relacionada
