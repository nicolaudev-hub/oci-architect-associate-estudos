# Módulo 17 · Aula 06 — Demo: Replication Policy com Versioning

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
A demo replica um bucket com versionamento ativo e mostra que a replicação só leva a versão mais recente de cada objeto. Na origem, o arquivo tem duas versões. No destino, existe só a mais recente, sem histórico. Isso confirma, na prática, a regra da aula 17.4.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Preparação**
- Destino: o bucket demo-dst em Ashburn (reutilizado, e conferido que está vazio)
- Origem: o bucket demo-aa-version, com versionamento ativo
- Replication policy: origem → Ashburn / demo-dst

**2. Primeiro upload:** test.txt com "version 01" (11 bytes) → replicado no destino ✅

**3. Segundo upload:** o mesmo arquivo, com "version 02" adicionado (22 bytes), sobrescrevendo

**4. Comparar**

| | Origem (com versionamento) | Destino |
|---|---|---|
| Objeto mais recente | 22 bytes ("version 01" + "version 02") | 22 bytes (o mesmo conteúdo) ✅ |
| Versões anteriores | A versão de 11 bytes, visível em View versions | Nenhuma |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Isso fecha o desenho de proteção do backup do lab, porque mostra o que cada recurso cobre e o que não cobre:

| Ameaça | Replicação | Versionamento | Retention rules |
|---|---|---|---|
| Problema na região inteira | ✅ Protege | ❌ | ❌ |
| Sobrescrita por engano | ❌ (a sobrescrita é replicada) | ✅ Protege (só na origem) | ✅ Impede |
| Exclusão por engano ou por ataque | ❌ (a exclusão é replicada) | ✅ Protege (só na origem) | ✅ Impede |

Ou seja: com replicação + versionamento, o histórico de versões só existe em São Paulo. Se São Paulo cair, você tem em Vinhedo a última versão de cada arquivo, mas não o histórico. Para um lab, isso é suficiente.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A replicação só sincroniza a versão mais recente de cada objeto.
- As versões anteriores ficam só no bucket de origem.
- O bucket de destino não pode ter versionamento (é somente leitura, aula 17.4).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Numa origem com versionamento, o que a replicação leva para o destino?
2. Por que o destino não tinha as versões anteriores?
3. Se uma região cair, que proteção a replicação dá? E o que se perde do histórico?
## Referências
- Documentação oficial da OCI: link da página relacionada
