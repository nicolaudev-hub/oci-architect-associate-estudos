# Módulo 19 · Aula 12 — Block Volume: replicação entre regiões

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
A replicação entre regiões copia um block ou boot volume para outra região de forma contínua, automática e assíncrona. Enquanto um backup é uma foto de um momento, a réplica é a versão atual dos dados, por isso os dois se complementam (a réplica não substitui o backup). Para usar a réplica, por exemplo num desastre, você a ativa, e a OCI cria um volume novo a partir dela.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Replicação contínua, automática e assíncrona, para outra região
- Para block volumes e boot volumes
- Primeiro, uma sincronização inicial completa, que pode levar horas, conforme o tamanho e a quantidade de dados gravados
- Depois, a replicação é contínua
- Sem downtime e sem impacto no volume de origem

**Backup x réplica**

| | Backup | Réplica |
|---|---|---|
| O que guarda | Um snapshot de um momento (point-in-time) | A versão atual dos dados |
| Relação | Complementares: a réplica não substitui o backup |

**Limitações**
- ⚠️ Não dá para fazer resize com a replicação ativa. É preciso: desativar a replicação (o que apaga a réplica) → fazer o resize → reativar (a sincronização recomeça do zero)
- Não é suportada em volumes criptografados com chaves do cliente (customer-managed keys no Vault)
- A região de origem define quais regiões podem ser destino (ex.: Phoenix → Ashburn ou San Jose; UK West → London)
- É preciso estar inscrito (subscribed) na região de destino

**Usar a réplica:** ativar a réplica → a OCI clona a réplica num volume novo, que pode ser anexado

**Custos**
- Armazenamento da réplica na região de destino, cobrado sempre pelo preço do Lower Cost, qualquer que seja o nível do volume de origem
- Custos de rede da replicação entre regiões

**Casos de uso**
- Recuperação de desastres, se a região principal ficar indisponível
- Migração
- Expansão do negócio para outra região

**Como ativar:** volume → Edit → ativar a cross-region replication → região de destino (e o AD, se houver mais de um) → nome da réplica  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare na pegadinha do backup × réplica, a mesma do Object Storage (17.2): se um arquivo for apagado ou corrompido na origem, o problema também é replicado, porque a réplica segue o estado atual. Por isso, a réplica protege contra a perda de uma região, e o backup protege contra erros e ataques. Num plano completo, os dois andam juntos.

Para o lab, a replicação contínua provavelmente não vale a pena: ela custa armazenamento + rede o tempo todo. A cópia manual de um backup para Vinhedo, de vez em quando (19.8), dá uma proteção parecida contra a perda da região, com muito menos custo. Antes de qualquer uma das duas, confira se São Paulo pode replicar para Vinhedo (a lista de regiões de destino aparece no console) e se a sua conta está inscrita lá.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Replicação contínua, automática e assíncrona.
- Primeiro uma sincronização inicial (pode levar horas), depois contínua.
- Complementa o backup, não substitui: backup = momento, réplica = estado atual.
- Para usar: ativar a réplica, que gera um volume novo (um clone da réplica).
- Sem resize com a replicação ativa: desativar (apaga a réplica) → resize → reativar (do zero).
- Não funciona com customer-managed keys.
- A réplica é cobrada como Lower Cost + custos de rede.
- As regiões de destino dependem da região de origem, e é preciso estar inscrito nelas.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre um backup e uma réplica entre regiões?
2. O que acontece logo depois de ativar a replicação? Quanto tempo pode levar?
3. Como aumentar um volume que tem replicação ativa? O que acontece com a réplica?
4. A replicação funciona com volumes criptografados com chaves do cliente?
5. Como usar a réplica num desastre?
6. Como a réplica é cobrada?
## Referências
- Documentação oficial da OCI: link da página relacionada
