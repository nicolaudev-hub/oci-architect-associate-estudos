# Módulo 15 · Aula 12 — Demo: mudar o tier (manual e auto-tiering)

> 📅 Data: 2026-12-30 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
A demo muda o tier de objetos à mão (Standard → Infrequent Access e Standard → Archive), ativa o auto-tiering no bucket e faz o restore de um objeto do Archive. O restore não tira o objeto do Archive para sempre: ele fica disponível para download por um período (de 1 a 240 horas, padrão de 24), com o status "Archive Restored", e depois volta a ficar inacessível.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Mudar o tier à mão:** Bucket → Objects → objeto → Actions → Update storage tier → Standard, Infrequent Access ou Archive
- Standard → Infrequent Access: o objeto continua podendo ser baixado, e dá para voltar ao Standard
- ⚠️ Risco financeiro: tirar do Infrequent Access antes de 31 dias, ou deixar lá um objeto muito acessado (taxa por GB lido)

**2. Ativar o auto-tiering:** Bucket → Details → Auto-tiering → Enable
- Objeto sem acesso por 31 dias → vai para o Infrequent Access
- Objeto acessado → volta para o Standard e o contador recomeça
- Sem a cobrança proporcional dos 31 dias e sem taxa de leitura nesses movimentos
- Pode ser ativado ou desativado a qualquer momento
- ⚠️ Exige uma policy que dê ao serviço Object Storage permissão para mover os objetos entre tiers. Na forma, algo como:

    Allow service objectstorage-<região> to manage object-family in compartment <compartment>

**3. Mandar para o Archive:** Update storage tier → Archive
- O Download some do menu Actions: o objeto não pode mais ser lido diretamente

**4. Restore do Archive:** Actions → Restore
- Tempo de disponibilidade: de 1 a 240 horas (padrão: 24 h)
- O restore leva um tempo para processar
- Depois: status "Restored" → Download volta a funcionar → o tier aparece como "Archive Restored"
- Passado o período escolhido, o objeto volta ao Archive e o download some de novo

**Estados de um objeto no Archive**

| Estado | Download? |
|---|---|
| Archive | Não |
| Restoring | Não (em processamento) |
| Archive Restored | Sim, pelo período escolhido (1 a 240 h, padrão 24 h) |
| Depois do período | Volta ao Archive, sem download |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que o auto-tiering precisa de uma policy para um serviço (não para um usuário nem para uma VM). É o terceiro tipo de "quem recebe a permissão" no IAM da OCI:

| Quem recebe | Exemplo |
|---|---|
| Group | Os administradores do OSMH (aula 14.12) |
| Dynamic group | As VMs que rodam o Run Command (aula 14.16) |
| Service | O Object Storage, para mover objetos entre tiers |

Isso cai muito na prova. A replicação entre regiões e as lifecycle policies também usam policies de serviço desse tipo.

E o restore temporário importa para um plano de recuperação: se o seu backup estiver no Archive, você precisa de cerca de 1 hora para o restore e tem uma janela limitada para baixar. Planeje isso antes do dia em que precisar.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Mudar o tier de um objeto: Actions → Update storage tier.
- O default tier do bucket não muda, mas o tier de cada objeto sim (em buckets Standard).
- Auto-tiering: 31 dias sem acesso → Infrequent Access. Acesso → volta ao Standard.
- O auto-tiering precisa de uma policy para o serviço Object Storage.
- Objeto no Archive: precisa de restore antes do download.
- Restore: disponível de 1 a 240 h, padrão de 24 h, com o status "Archive Restored".
- Depois do período, o objeto volta a ficar só no Archi
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Como mudar o tier de um objeto pelo console?
2. Quando o auto-tiering move um objeto para o Infrequent Access? E quando ele volta?
3. Que permissão o auto-tiering exige, e para quem?
4. O que acontece com as opções de um objeto depois que ele vai para o Archive?
5. Por quanto tempo um objeto restaurado fica disponível? Qual é o padrão?
6. O que significa o status "Archive Restored", e o que acontece depois do período?
## Referências
- Documentação oficial da OCI: link da página relacionada
