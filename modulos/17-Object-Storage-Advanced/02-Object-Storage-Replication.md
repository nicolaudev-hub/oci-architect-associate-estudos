# Módulo 17 · Aula 02 — Object Storage Replication

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Uma replication policy copia automaticamente, e de forma assíncrona, os objetos de um bucket de origem para um bucket de destino, na mesma região ou em outra. O destino vira somente leitura. Só os objetos enviados depois da criação da policy são replicados, e as exclusões na origem também são replicadas. A relação é sempre 1 para 1, sem replicação em cadeia.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Origem → destino, na mesma região ou em outra
- O destino passa a ser somente leitura, atualizado só pela replicação
- Objetos enviados depois da criação da policy → replicados de forma assíncrona
- ⚠️ Objetos que já estavam na origem antes da policy → não são replicados
- Objetos apagados na origem → apagados também no destino
- Objetos no destino com o mesmo nome de um objeto da origem → sobrescritos

**Benefícios**
- Recuperação de desastres (disaster recovery)
- Requisitos de residência de dados e compliance
- Proteção contra falhas de uma região inteira
- Menor latência, com cópias mais perto dos usuários

**Criar a policy:** nome + região de destino + bucket de destino
- ⚠️ A policy não cria o bucket de destino: ele precisa existir antes

**Limites**

| Regra | Detalhe |
|---|---|
| Policies por bucket de origem | No máximo 1 |
| Origens por bucket de destino | No máximo 1 |
| Destinos por bucket de origem | No máximo 1 |
| Replicação em cadeia | Não: um destino não pode ser origem de outra replicação |
| Tiers | Origem e destino podem ser Standard ou Archive |

**Parar a replicação** (necessário, por exemplo, para apagar o bucket de destino)
- Apagar a replication policy na origem, ou
- Parar a replicação no destino, deixando o bucket gravável de novo
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Uma pegadinha importante (na prova e na vida real): replicação não é backup. Se alguém apagar um objeto na origem (ou um ransomware apagar tudo), a exclusão também é replicada, e as duas cópias somem. A replicação protege contra a perda de uma região, não contra uma exclusão.

Por isso, a combinação completa para o backup do lab seria:
- Replicação para Vinhedo: protege contra problemas na região de São Paulo.
- Versionamento ou retention rules: protegem contra exclusão e sobrescrita (próximas aulas).

E repare no "objetos anteriores à policy não são replicados", que é o contrário das lifecycle policies (15.13), que valem também para o que já existia. Esse é um par confuso clássico:

| | Vale para objetos que já existiam? |
|---|---|
| Lifecycle policy | Sim |
| Replication policy | Não |

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Mesma região ou outra região.
- O destino fica somente leitura.
- Replicação assíncrona.
- Objetos anteriores à policy não são replicados.
- Exclusões na origem são replicadas no destino.
- O bucket de destino precisa ser criado antes.
- Relação 1:1: uma policy por origem, uma origem por destino, um destino por origem.
- Sem replicação em cadeia.
- Para apagar o destino, pare a replicação antes (pela origem ou pelo destino).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que acontece com o bucket de destino depois que a replication policy é criada?
2. Os objetos que já estavam na origem antes da policy são replicados?
3. O que acontece no destino quando um objeto é apagado na origem?
4. Quais são os limites de origens, destinos e policies?
5. A replicação em cadeia é suportada? Explique.
6. Por que replicação não substitui um backup?
## Referências
- Documentação oficial da OCI: link da página relacionada
