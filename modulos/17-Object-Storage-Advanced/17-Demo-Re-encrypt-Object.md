# Módulo 17 · Aula 17 — Demo: re-encrypt de um objeto

> 📅 Data: 2026-12-30 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
Trocar a chave de um bucket (por exemplo, de uma chave da Oracle para uma chave do cliente) não recriptografa sozinho os objetos que já estavam lá. Para isso existe o Re-encrypt: no bucket inteiro (um work request que aplica a chave nova a todos os objetos) ou em objetos individuais. No objeto, dá para usar a chave do bucket (na versão mais recente) ou uma chave diferente, só para aquele objeto.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Re-encrypt do bucket inteiro**
- O bucket demo-aa-console já usava a demokey-AES (demo 17.16)
- ⚠️ Depois de trocar de uma chave da Oracle para uma chave do cliente, é preciso fazer: Bucket → Actions → Re-encrypt
- Cria um work request que aplica a nova chave a todos os objetos → acompanhe até "Completed"

**2. Re-encrypt de um objeto:** Objects → objeto → Actions → Re-encrypt

| Opção | O que faz |
|---|---|
| Use the key assigned to the bucket | Recriptografa o objeto com a versão mais recente da chave do bucket |
| Use customer-managed key | Escolhe um vault (o mesmo ou outro) e outra chave, só para esse objeto (a demo usou uma segunda chave) |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O re-encrypt fecha o ciclo da rotação de chaves da aula 17.13: rotacionar a chave no Vault gera uma nova versão, mas os objetos antigos continuam criptografados com a versão antiga até um re-encrypt. Em empresas com regras de compliance (por exemplo, "rotacionar as chaves a cada ano"), o processo completo é:

1. Rotacionar a chave no Vault (nova versão)
2. Fazer o re-encrypt dos buckets
3. Só depois desativar a versão antiga, se a política exigir

Se você desativar a versão antiga antes do re-encrypt, os objetos que ainda usam essa versão ficam inacessíveis.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Trocar a chave do bucket não recriptografa os objetos existentes: use o Re-encrypt.
- Re-encrypt do bucket = um work request que aplica a chave a todos os objetos.
- Re-encrypt de um objeto = com a chave do bucket (na versão mais recente) ou com outra chave.
- Um objeto pode ter uma chave diferente da chave do bucket.
- Lembretes: as retention rules não bloqueiam o re-encrypt (17.7), e as versões anteriores também são recriptografadas (17.4).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Depois de trocar a chave de um bucket, os objetos existentes passam a usar a chave nova automaticamente?
2. O que o Re-encrypt do bucket faz?
3. Quais são as duas opções de Re-encrypt de um objeto?
4. Um objeto pode usar uma chave diferente da chave do bucket?
5. Por que é preciso fazer o re-encrypt antes de desativar uma versão antiga de uma chave?
## Referências
- Documentação oficial da OCI: link da página relacionada
