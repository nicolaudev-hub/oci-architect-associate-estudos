# Módulo 13 · Aula 14 — Demo: Preemptible Instances

> 📅 Data: 2026-12-29 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo cria uma instância preemptible e mostra a parte que mais importa na prática: reagir ao encerramento. Como a OCI pode recuperar a capacidade a qualquer momento, cria-se uma regra no Events Service que, ao detectar o evento de preempção, dispara uma ação (aqui, um e-mail pelo Notifications).

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar a instância preemptible**
- Compute → Instances → Create instance → nome: demo-preemptible
- Região Phoenix (3 ADs) → Placement → Advanced options → Preemptible capacity
- Imagem Oracle Linux 9, shape padrão
- VCN demoVCN, subnet pública, IP público
- Sem chave SSH (a demo nem acessa a VM)

**2. Conferir a limitação**
- Edit instance → só o nome pode ser mudado (sem mudar o shape nem o tamanho, ao contrário do on demand)

**3. Criar a regra de evento**
- Observability & Management → Events Service → Rules → Create rule → nome: preemptible-events
- Condição: Service = Compute → Event type = Instance - Preemptible Action
- Ação: Notifications → tópico já criado (OCI-AA-Demo-topic) → envia um e-mail

**Ações possíveis da regra**

| Ação | Uso |
|---|---|
| Notifications | Avisar uma pessoa (e-mail etc.), como na demo |
| Functions | Executar código automaticamente (recomendado em produção) |
| Streaming | Mandar o evento para um fluxo que outro sistema processa |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Essa demo é o primeiro contato com automação orientada a eventos: algo acontece na nuvem → uma regra detecta → uma ação é disparada. É o mesmo padrão que você vai usar em DevOps o tempo todo (alertas do Grafana indo para o Telegram, por exemplo).

E combina com a ideia do seu bot: em vez de e-mail, o tópico do Notifications pode chamar uma Function ou um webhook HTTPS. Assim, um aviso de preempção poderia chegar no seu Telegram, com a mesma lógica de "human-in-the-loop".
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Use preemptible para cargas curtas e não críticas.
- A preemptible é escolhida em Placement → Advanced options → capacity type.
- Depois de criada, só o nome pode ser editado.
- Para reagir à preempção: Events Service, com o evento Compute "Instance - Preemptible Action".
- Ações de uma regra de evento: Notifications, Functions ou Streaming.
- Em produção, o instrutor recomenda Functions ou Streaming, para acionar um fluxo automático em vez de só um e-mail.
- As aplicações devem ser stateless (sem estado guardado só na máquina), porque a VM pode sumir.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde se escolhe a capacidade preemptible ao criar uma instância?
2. Que serviço detecta que uma preemptible vai ser encerrada, e qual é o tipo de evento?
3. Quais são as três ações possíveis de uma regra do Events Service?
4. Por que o instrutor recomenda Functions ou Streaming em produção, em vez de só uma notificação?
5. O que significa dizer que uma aplicação numa preemptible deve ser stateless?
## Referências
- Documentação oficial da OCI: link da página relacionada
