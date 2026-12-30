# Módulo 17 · Aula 18 — Demo: automação baseada em mudanças de estado dos objetos

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
A demo monta uma automação orientada a eventos. Quando um objeto é criado num bucket, o Events Service detecta o evento e dispara uma ação, aqui uma notificação por e-mail. O caminho tem três peças: o bucket emitindo eventos, uma regra no Events Service e um tópico do Notifications com uma assinatura (subscription) confirmada.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Notifications: o tópico e a assinatura**
- Developer Services → Application Integration → Notifications → Create topic → os-automation
- Subscriptions → Create subscription → tópico os-automation → protocolo: Email → endereço de e-mail
- Protocolos possíveis: Email, Function, URL personalizada (HTTPS), PagerDuty, Slack, SMS
- A assinatura fica Pending até você clicar em "Confirm subscription" no e-mail → Active

**2. Events Service: a regra**
- Observability & Management → Events Service → Rules → Create rule → demo-rule
- Condições: Event type (ou filter tag)
  - Service: Object Storage
  - Event type: Object - Create (dá para adicionar outros, como Object - Update, e mais condições)
- Ação:

| Ação | Para quê |
|---|---|
| Streaming | Publicar o evento num fluxo de dados em tempo real |
| Notifications | Avisar (a escolhida na demo) |
| Functions | Executar código para reagir ao evento |

- Compartment → tópico os-automation → Create rule

**3. O bucket precisa emitir eventos**
- O bucket demo-automation estava com a opção de eventos ativada (Emit object events). Sem ela, o bucket não gera eventos e a regra nunca dispara

**4. Testar:** upload do test.txt no bucket → e-mail: "o test.txt foi enviado para o bucket demo-automation" ✅

**O fluxo**

    Upload no bucket (com eventos ativos)
            ↓
    Events Service (regra: Object Storage + Object - Create)
            ↓
    Notifications (tópico os-automation)
            ↓
    Assinatura (e-mail confirmado)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
É o mesmo padrão das aulas 14.14 (preemptible) e 14.19 (manutenção), agora com o Object Storage. Para o backup do lab, duas automações úteis:
- Avisar quando um backup novo chega ao bucket (Object - Create): se o aviso não chegar num dia, o backup falhou.
- Avisar quando um objeto é apagado (Object - Delete): um alerta de segurança contra exclusões inesperadas.

E a assinatura por URL personalizada (HTTPS) é a ponte para o seu Telegram: em vez de e-mail, o Notifications pode chamar um webhook. Lembre de guardar o token do bot no Bitwarden, nunca no repositório.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O bucket precisa estar com a emissão de eventos de objetos ativada.
- Peças: Events Service (regra) → ação (Notifications, Functions ou Streaming).
- Notifications = tópico + assinaturas.
- Uma assinatura de e-mail fica Pending até a confirmação.
- Protocolos de assinatura: Email, Function, HTTPS (URL), PagerDuty, Slack, SMS.
- Uma regra pode ter vários tipos de evento e várias condições.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as três peças da automação mostrada na demo?
2. O que o bucket precisa ter ativado para gerar eventos?
3. Por que a assinatura de e-mail ficou como Pending?
4. Que protocolos uma assinatura do Notifications pode usar?
5. Quais são as três ações possíveis numa regra do Events Service?
6. Cite uma automação útil com eventos do Object Storage num cenário de backup.
## Referências
- Documentação oficial da OCI: link da página relacionada
