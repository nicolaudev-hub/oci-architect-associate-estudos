# Módulo 19 · Aula 04 — Backups de Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
Um backup de block volume é um snapshot do volume num momento específico (point-in-time). Ele é criptografado, guardado no Object Storage e pode ser restaurado como um volume novo em qualquer AD da mesma região, ou copiado para outra região. O backup pode ser manual (sob demanda, incremental ou full) ou por uma policy com agenda: as da Oracle (Bronze, Silver, Gold), que não podem ser mudadas, ou as suas, personalizadas.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Snapshot point-in-time dos dados do volume
- Criptografado e guardado no Object Storage
- Restaurado como um volume novo, em qualquer AD da mesma região (recuperação de desastres dentro da região)
- As tags do volume de origem vão junto com o backup
- Pode ser copiado para outra região (para recuperação de desastres de uma região inteira)
- Pode ser feito com o volume anexado ou desanexado
- O primeiro backup depois de um resize é full

**Dois tipos de backup**

| Tipo | O que inclui |
|---|---|
| Incremental | Só as mudanças desde o último backup |
| Full | Tudo, desde que o volume foi criado |

- Se o primeiro backup de um volume for incremental, ele é, na prática, um full

**Duas formas de fazer o backup**

| Forma | Como |
|---|---|
| Manual | Sob demanda, uma vez. Você escolhe incremental ou full |
| Policy | Uma agenda de backups automáticos |

**Policies da Oracle (não podem ser modificadas)**

| Policy | Diários | Semanais (domingo) | Mensais (dia 1) | Anuais (janeiro) |
|---|---|---|---|---|
| Bronze | — | — | ✅ guardados por 12 meses | ✅ guardados por 5 anos |
| Silver | — | ✅ guardados por 4 semanas | ✅ | ✅ |
| Gold | ✅ guardados por 7 dias | ✅ | ✅ | ✅ |

- Todos são incrementais
- Mnemônico: cada nível "acumula" o anterior. Bronze = mensal + anual. Silver = + semanal. Gold = + diário

**Policies personalizadas (user-defined)**
- Uma policy com um ou mais schedules
- Schedule: frequência (diária, semanal, mensal ou anual) + retenção (em dias, semanas, meses ou anos)
- Permitem backups automáticos entre regiões (cross-region)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Antes de escolher uma policy no lab, confira o limite de backups do Always Free (pelo que eu sei, um número pequeno de backups de volume no total, algo como 5). As policies da Oracle guardam muitos backups: só a Bronze mantém 12 mensais. Ou seja, qualquer uma delas passaria do limite gratuito.

A opção certa para o lab é uma policy personalizada, com poucos backups. Por exemplo: um backup semanal do boot volume da A1, guardado por 4 semanas. Assim, você sempre tem 4 pontos de restauração e fica dentro do limite (confira o limite atual antes de montar).

E repare que o backup "do disco" fica no Object Storage, mas não aparece nos seus buckets: ele é gerenciado pelo serviço de Block Volume.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Backup = snapshot point-in-time, criptografado, no Object Storage.
- Restauração: em qualquer AD da mesma região. Para outra região, copie o backup.
- Incremental = só as mudanças. Full = tudo. O primeiro incremental é, na prática, full.
- Manual ou por policy.
- As policies da Oracle (Bronze, Silver, Gold) não podem ser modificadas.
- Bronze: mensal (12 meses) + anual (5 anos). Silver: + semanal. Gold: + diário (7 dias).
- Só as policies personalizadas permitem backups automáticos para outra região.
- O primeiro backup depois de um resize é full.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é um backup de block volume, e onde ele fica guardado?
2. Em que ADs um backup pode ser restaurado? E como levar para outra região?
3. Qual é a diferença entre um backup incremental e um full? O que acontece se o primeiro backup for incremental?
4. O que cada policy da Oracle (Bronze, Silver, Gold) inclui?
5. Dá para modificar uma policy da Oracle? E o que uma policy personalizada permite que as da Oracle não permitem?
6. Por que, no Always Free, uma policy personalizada faz mais sentido que as da Oracle?
## Referências
- Documentação oficial da OCI: link da página relacionada
