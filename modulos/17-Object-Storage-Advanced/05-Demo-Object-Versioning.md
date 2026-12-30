# Módulo 17 · Aula 05 — Demo: Object Versioning

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo compara o bucket com e sem versionamento. Sem versionamento, uma sobrescrita apaga o conteúdo anterior para sempre. Com versionamento, cada sobrescrita vira uma versão anterior recuperável, e uma exclusão só cria um delete marker: o objeto continua lá, escondido. Para apagar um objeto de vez, é preciso apagar todas as versões dele, inclusive o delete marker.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Sem versionamento**
- Bucket demo-aa-version (criado sem versionamento)
- Upload do demo01.txt com "initial text" → editar para "change text" → upload sobrescrevendo
- Download → só o texto novo. Não sobra nenhum vestígio da versão anterior

**2. Ativar o versionamento:** Bucket → Details → Object versioning → Enable
- Aviso: não dá para desativar depois, só suspender

**3. Com versionamento**
- Editar o arquivo para "version 01" → upload sobrescrevendo
- O objeto na lista mostra a versão mais recente ("version 01")
- Actions → View versions → aparece também a versão anterior ("change text"), que pode ser baixada
- A versão "initial text" não aparece: ela foi sobrescrita antes de o versionamento ser ativado

**4. Apagar com versionamento**
- Actions → Delete → o objeto some da lista, mas não foi apagado de verdade
- Actions → Show deleted objects → View versions → as duas versões + um delete marker

**5. Restaurar**
- Baixar uma versão anterior e enviá-la de novo, ou
- Reenviar o arquivo → ele vira a versão mais recente
- Histórico: latest + delete marker + as duas versões anteriores

**6. Apagar de vez:** apagar todas as versões, inclusive o delete marker → o objeto finalmente some

**Resumo**

| Ação | Sem versionamento | Com versionamento |
|---|---|---|
| Sobrescrever | O conteúdo anterior se perde | O anterior vira uma versão anterior |
| Apagar | Exclusão permanente | Cria um delete marker, e as versões ficam |
| Apagar de vez | Um delete basta | Apagar todas as versões e o delete marker |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que a primeira versão ("initial text") se perdeu porque foi sobrescrita antes de o versionamento ser ativado. É uma lição prática: ative o versionamento no bucket de backup antes do primeiro backup, não depois do primeiro problema.

E o delete marker explica a pergunta "cadê o espaço?": um objeto apagado num bucket com versionamento continua ocupando espaço (e sendo cobrado), porque as versões ficam lá. Para não estourar a cota, use a lifecycle policy que apaga as versões anteriores depois de alguns dias, como vimos na 17.4.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O versionamento pode ser ativado na criação do bucket ou depois.
- Só protege o que acontecer depois de ativado.
- Delete com versionamento = delete marker. O objeto pode ser recuperado.
- Para ver objetos apagados: Show deleted objects.
- Para ver o histórico: View versions.
- Apagar de vez = apagar todas as versões, inclusive o delete marker.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que a versão "initial text" não apareceu no histórico?
2. Onde ver as versões anteriores de um objeto?
3. O que acontece quando você apaga um objeto num bucket com versionamento?
4. Como ver e restaurar um objeto apagado?
5. Como apagar um objeto de vez num bucket com versionamento?
6. Por que um objeto apagado ainda pode ocupar espaço no bucket?
## Referências
- Documentação oficial da OCI: link da página relacionada
