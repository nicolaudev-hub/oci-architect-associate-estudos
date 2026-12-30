# Módulo 17 · Aula 10 — Demo: Object Copy

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo copia o mesmo objeto de Phoenix para Ashburn várias vezes, uma com cada regra de sobrescrita, e mostra quando a cópia funciona e quando falha. Os erros mais úteis: "do not overwrite" falha se já existe um objeto com o mesmo nome no destino, e "If-match failed" aparece quando o ETag informado não bate. Cada cópia bem-sucedida gera um ETag novo no destino.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Preparação**
- Origem: bucket demo-aa-console (Phoenix), com os 3 arquivos de exemplo
- Destino: bucket demo-copy (Ashburn), criado antes e vazio

**Caminho:** objeto → Actions → Copy
- Namespace de destino (o mesmo), região (Ashburn), bucket (o nome é digitado: demo-copy), nome do objeto, tier no destino (Standard) e regra de sobrescrita

**Os testes**

| # | Regra | Situação | Resultado |
|---|---|---|---|
| 1 | Overwrite destination object | Destino vazio | ✅ Copiado |
| 2 | Do not overwrite any destination object | O sample01 já existe no destino | ❌ Falha: o objeto já existe |
| 3 | Overwrite only if destination matches the ETag | ETag do destino com o último dígito trocado | ❌ "If-match failed on destination object" |
| 4 | Overwrite only if destination matches the ETag | ETag correto do destino | ✅ Copiado. O objeto no destino ganha um ETag novo |
| 5 | Copy only if source matches the ETag | O console preenche o ETag atual da origem | ✅ Copiado (falharia se a origem mudasse antes da cópia) |

- O ETag de um objeto aparece em View object details
- A cópia pode ser acompanhada em Work requests
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O instrutor fecha com um ponto importante: essas regras fazem mais sentido em automação. Num script, a sequência seria algo como:
1. Ler o ETag do objeto de origem
2. Processar ou validar o arquivo
3. Copiar com "copy only if source matches", garantindo que o arquivo copiado é exatamente o que foi validado, mesmo que alguém o tenha alterado no meio do caminho

Na CLI, isso aparece como parâmetros do oci os object copy (confira os nomes exatos com --help, porque não estão na demo).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O bucket de destino precisa existir antes.
- O tier no destino pode ser escolhido na cópia.
- "Do not overwrite" falha se existir um objeto com o mesmo nome, qualquer que seja o conteúdo.
- ETag errado → "If-match failed".
- Cada cópia gera um ETag novo no objeto de destino.
- As regras com ETag são mais úteis em scripts e programas do que em cópias manuais.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde fica a opção de copiar um objeto, e o que precisa existir antes?
2. Por que a cópia com "do not overwrite" falhou?
3. Que erro aparece quando o ETag informado não bate com o do destino?
4. O que acontece com o ETag do objeto de destino depois de uma cópia?
5. Em que situação a regra "copy only if source matches the ETag" falharia?
## Referências
- Documentação oficial da OCI: link da página relacionada
