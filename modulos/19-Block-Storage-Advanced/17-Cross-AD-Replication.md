# Módulo 19 · Aula 17 — Block Volume: replicação entre Availability Domains

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A replicação entre ADs copia block volumes, boot volumes e volume groups para outro AD da mesma região. Funciona igual à replicação entre regiões (contínua, ativação da réplica, mesmas limitações), com uma diferença importante de custo: não há custo de rede, só o armazenamento da réplica, cobrado como Lower Cost. Na configuração, a região de destino é a mesma, e só muda o AD.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que replica**
- Block volumes, boot volumes e volume groups
- Para outro AD da mesma região (só em regiões com mais de um AD)

**Igual à replicação entre regiões (19.12)**
- Sem downtime nem impacto no volume de origem
- Para usar: ativar a réplica, o que cria um volume novo (clone da réplica)
- Sem resize com a replicação ativa: desativar (apaga a réplica) → resize → reativar (recomeça do zero)
- Não suportada com customer-managed keys

**Como configurar**
- Volume → Edit → Cross AD or Region Replication → região de destino: a mesma (ex.: Ashburn → Ashburn) → outro AD (ex.: AD 2) → nome da réplica

**Entre ADs x entre regiões**

| | Entre ADs | Entre regiões |
|---|---|---|
| Destino | Outro AD da mesma região | Outra região |
| Armazenamento da réplica | Cobrado como Lower Cost | Cobrado como Lower Cost |
| Custo de rede | ❌ Não tem | ✅ Tem |
| Protege contra | Problemas num AD | Problemas na região inteira |
| Configuração | Região igual, AD diferente | Região diferente (+ AD) |
| Customer-managed keys | Não suportadas | Não suportadas |
| Resize | Desativar → resize → reativar | Desativar → resize → reativar |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Em São Paulo, que tem um AD só, a replicação entre ADs não existe: a única opção é entre regiões. É por isso que, para o seu lab, a proteção contra a perda do AD único passa necessariamente por outra região (Vinhedo), como já tínhamos visto nas aulas 15.4 e 17.2. A replicação entre ADs é para regiões como Ashburn e Phoenix, que têm três.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Replica block volumes, boot volumes e volume groups para outro AD da mesma região.
- Réplica cobrada como Lower Cost, sem custo de rede (diferente da replicação entre regiões).
- Sem resize com a replicação ativa.
- Não funciona com customer-managed keys.
- Para usar a réplica: ativar (cria um volume novo).
- Na configuração: mesma região, outro AD.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que a replicação entre ADs pode replicar?
2. Qual é a principal diferença de custo entre a replicação entre ADs e entre regiões?
3. Como a réplica é cobrada?
4. O que é preciso fazer para aumentar um volume com replicação entre ADs ativa?
5. Por que a replicação entre ADs não é possível na região de São Paulo?
## Referências
- Documentação oficial da OCI: link da página relacionada
