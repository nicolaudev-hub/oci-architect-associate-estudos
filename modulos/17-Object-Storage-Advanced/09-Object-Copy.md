# Módulo 17 · Aula 09 — Object Copy

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O object copy copia objetos, sob demanda, para outro bucket, na mesma região ou em outra. A cópia é assíncrona, não cria o bucket de destino e não funciona direto do Archive (é preciso fazer o restore antes). O objeto copiado ganha um ETag novo. Na cópia, você escolhe uma de quatro regras de sobrescrita, algumas baseadas no ETag para evitar sobrescrever ou copiar a versão errada.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Destino: outro bucket, na mesma região ou em outra
- Assíncrono
- ⚠️ Objetos no Archive não podem ser copiados diretamente (faça o restore primeiro)
- Não cria o bucket de destino
- O objeto de destino recebe um ETag novo

**ETag (entity tag):** um identificador da versão do conteúdo de um objeto. Se o conteúdo muda, o ETag muda.

**As 4 regras de sobrescrita**

| Regra | O que faz | Quando usar |
|---|---|---|
| Overwrite destination object (padrão) | Sobrescreve sempre | Qualquer cópia, sem condição de ETag |
| Do not overwrite any destination object | Nunca sobrescreve um objeto que já exista no destino | Proteger uma cópia já existente, qualquer que seja o ETag dela |
| Overwrite destination object only if it matches the specified ETag | Só sobrescreve se o ETag do objeto de destino for o que você informou | Evitar sobrescrever por engano um objeto de destino diferente do esperado |
| Copy object only if the source matches the specified ETag | Só copia se o ETag do objeto de origem for o que você informou | Garantir que só a versão certa da origem seja copiada |

**O que informar na cópia**
- Namespace de destino, região de destino, bucket de destino
- Opcionais: nome do objeto no destino e tier de armazenamento no destino
- A regra de sobrescrita

**Object copy x replicação (completando a 15.9)**

| | Object copy | Replicação |
|---|---|---|
| Quando acontece | Sob demanda | Automática e contínua |
| Objetos antigos | Copia qualquer objeto que você escolher | Só os enviados depois da policy |
| Tier no destino | Você pode escolher | O tier padrão do bucket de destino |
| Destino | Gravável normalmente | Fica somente leitura |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
As regras com ETag resolvem um problema clássico de sistemas distribuídos chamado "concorrência otimista": em vez de travar o arquivo, você diz "só faça a operação se ninguém tiver mudado o objeto desde a última vez que eu olhei". O mesmo conceito aparece em APIs HTTP (o cabeçalho If-Match) e no Terraform (o state locking, de outra forma).

Para o lab, a regra "do not overwrite" é útil num script de backup que copia para outra região: se o arquivo já existe no destino, ele não é copiado de novo, o que economiza tempo e requisições.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Mesma região ou outra região, de forma assíncrona.
- Não copia direto do Archive: precisa do restore antes.
- Não cria o bucket de destino.
- O objeto copiado recebe um ETag novo.
- 4 regras: overwrite (padrão), do not overwrite, overwrite only if destination matches ETag, copy only if source matches ETag.
- "Só a versão certa da origem" → copy only if source matches ETag.
- "Não sobrescrever o destino errado" → overwrite only if destination matches ETag.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O object copy funciona entre regiões diferentes? É síncrono ou assíncrono?
2. Dá para copiar um objeto que está no Archive? O que fazer?
3. O que é o ETag, e o que acontece com ele numa cópia?
4. Quais são as quatro regras de sobrescrita? Qual é a padrão?
5. Qual regra usar para garantir que só uma versão específica da origem seja copiada?
6. Cite duas diferenças entre o object copy e a replicação.
## Referências
- Documentação oficial da OCI: link da página relacionada
