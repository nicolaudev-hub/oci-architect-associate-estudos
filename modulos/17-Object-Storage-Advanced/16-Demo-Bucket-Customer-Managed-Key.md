# Módulo 17 · Aula 16 — Demo: criar um bucket com Customer Managed Key

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Por padrão, os buckets são criptografados com chaves gerenciadas pela Oracle. A demo troca isso por uma chave gerenciada pelo cliente (customer-managed key), guardada no OCI Vault, num bucket que já existia. A chave precisa ser AES, e, de novo, quem precisa de permissão é o serviço: o Object Storage da região precisa de uma policy para usar as chaves do Vault.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Duas formas de usar uma chave própria**

| Quando | Como |
|---|---|
| Na criação do bucket | Encryption → "Encrypt using customer-managed keys" → compartment do vault → vault → compartment da chave → chave |
| Num bucket existente | Bucket → Details → Encryption key (Oracle-managed keys) → Assign key |

**1. Assign key**
- Como o vault e a chave estão no mesmo compartment do bucket, os campos já vêm preenchidos: demovault e demokey-AES
- Só aparecem chaves AES: o Object Storage filtra as outras

**2. O erro:** "Not authorized or KMS key does not exist"
- A chave existe. Falta a permissão para o serviço

**3. A policy (para o serviço, não para o usuário)**
- Identity & Security → Policies → a demo usou uma policy já existente, Service-Vault-Access, onde ficam as permissões de serviços para o Vault (já havia uma para o File Storage) → adicionar a linha:

    Allow service objectstorage-us-phoenix-1 to use keys in compartment OCI-AA-Demos

- objectstorage-<região> é o nome do serviço do Object Storage em cada região (em São Paulo, objectstorage-sa-saopaulo-1)

**4. Assign key de novo** → funciona ✅
- A partir daí, o bucket e os objetos passam a usar a chave do cliente
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Com esta aula, você já viu três vezes o mesmo padrão de "o serviço precisa de permissão": auto-tiering e lifecycle (15.12 e 15.14) e, agora, o Vault. É quase certo que algo assim apareça na prova. A diferença entre eles é o que o serviço pode fazer:

| Recurso | O que o serviço Object Storage precisa |
|---|---|
| Auto-tiering e lifecycle | manage object-family (mexer nos objetos) |
| Customer-managed key | use keys (usar as chaves do Vault) |

Um alerta importante sobre as chaves próprias: se a chave for apagada (ou desativada) no Vault, os dados criptografados com ela ficam inacessíveis para sempre, nem a Oracle consegue recuperar. É uma vantagem (você pode "destruir" dados apagando a chave, o que se chama crypto-shredding), mas também um risco: no lab, perder a chave seria perder os backups.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Padrão: chaves gerenciadas pela Oracle. Opção: chaves gerenciadas pelo cliente, no Vault.
- A chave pode ser definida na criação do bucket ou depois (Assign key).
- O Object Storage só aceita chaves AES.
- O serviço Object Storage precisa de uma policy: allow service objectstorage-<região> to use keys.
- O nome do serviço muda por região.
- Erro "Not authorized or KMS key does not exist" com a chave existindo = falta a policy.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é o tipo de criptografia padrão de um bucket?
2. Em que momentos dá para definir uma customer-managed key num bucket?
3. Que tipo de chave o Object Storage aceita?
4. Que erro apareceu, e por que a chave "não existia" se ela estava lá?
5. Escreva a policy que permite ao Object Storage de São Paulo usar as chaves de um compartment.
6. O que acontece com os dados se a customer-managed key for apagada?
## Referências
- Documentação oficial da OCI: link da página relacionada
