# Módulo 19 · Aula 09 — Clones de Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Um clone é uma cópia direta, de disco para disco, de um block volume num momento específico, sem passar pelo processo de backup e restauração. Ele fica pronto para uso rapidamente (os dados terminam de ser copiados em segundo plano), mas tem uma limitação importante: o clone é criado no mesmo AD, na mesma região e na mesma tenancy do volume original.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Cópia point-in-time, direta, disco a disco (deep copy) do volume de origem
- Copia tudo o que estava no volume no momento do clone
- Mudanças feitas depois no volume de origem não vão para o clone
- A operação é imediata: assim que o clone fica Available, já pode ser anexado e usado
- Os dados continuam sendo copiados em segundo plano, o que pode levar até 30 minutos, conforme o tamanho

**Onde o clone fica**
- Sempre na mesma região, no mesmo AD e na mesma tenancy do volume original
- Exemplo: um volume no AD 1 de Phoenix → o clone fica no AD 1 de Phoenix

**Quantos clones ao mesmo tempo**

| Volume de origem | Clones simultâneos |
|---|---|
| Anexado a uma instância | 1 de cada vez (espere o primeiro terminar) |
| Desanexado | Até 10 ao mesmo tempo |

**O que pode ser clonado**
- Block volumes
- Volume groups  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O clone é ideal para testar algo arriscado sem mexer no disco real. Por exemplo: clonar o volume de dados do GPS, anexar o clone a uma VM de teste e testar ali a migração para o Docker. Se der errado, o volume original nem foi tocado. Quando terminar o teste, apague o clone, porque ele ocupa espaço como um volume normal (e conta na cota gratuita).

A diferença prática para o backup: o clone é um volume pronto para usar, no mesmo AD. O backup é uma cópia guardada, que precisa de restauração, mas pode ir para outro AD ou outra região. A próxima aula compara os dois em detalhe.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Clone = cópia direta disco a disco, sem backup e restore.
- Point-in-time: mudanças posteriores na origem não vão para o clone.
- Disponível logo (Available), com a cópia terminando em segundo plano em até 30 minutos.
- Mesmo AD, mesma região, mesma tenancy.
- Origem anexada: 1 clone por vez. Origem desanexada: até 10 simultâneos.
- Dá para clonar volumes e volume groups.
- Lembrete (19.2): clonar num volume maior é uma forma de aumentar o tamanho.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é um clone de block volume?
2. As mudanças feitas na origem depois do clone aparecem no clone?
3. Quando o clone pode ser usado, e quanto tempo a cópia leva em segundo plano?
4. Em que AD e região o clone é criado?
5. Quantos clones podem ser criados ao mesmo tempo com o volume anexado? E desanexado?
6. Além de block volumes, o que mais pode ser clonado?
## Referências
- Documentação oficial da OCI: link da página relacionada
