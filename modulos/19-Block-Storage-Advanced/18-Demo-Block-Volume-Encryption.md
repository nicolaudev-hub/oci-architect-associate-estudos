# Módulo 19 · Aula 18 — Demo: criptografia de Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo cria um block volume criptografado com uma chave gerenciada pelo cliente (customer-managed key), guardada no Vault. É o mesmo padrão do Object Storage (17.16): a chave precisa ser AES, e o serviço Block Storage precisa de uma policy para usar as chaves. Novidade importante: a demo mostra que a replicação entre ADs ou regiões agora funciona com chaves do cliente, informando o OCID de uma chave para a réplica. Isso contradiz as aulas teóricas 19.12 e 19.17.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| 
**1. Começar a criar o volume:** nome: block-volume-demo → compartment → AD 1 → tamanho personalizado (o menor, provavelmente 50 GB) → desempenho mais baixo (Lower Cost)
- Criptografia: Encrypt using customer-managed keys → vault: demo-vault → chave
- ⚠️ Chaves RSA não funcionam: o Block Volume só aceita AES → escolher a demokey-AES

**2. O erro esperado:** "could not find the key or lacks permission" → Cancel

**3. A policy (para o serviço Block Storage):** Identity & Security → Policies → Service-Vault-Access (a mesma policy das demos do Object Storage) → adicionar:

    Allow service blockstorage to use keys in compartment OCI-AA-Demos

**4. Criar o volume de novo:** block-volume-demo01 → customer-managed keys → demo-vault → demokey-AES → Create
- Seção Encryption key: mostra a demokey-AES
- Pelo Edit, dá para trocar por outra chave ou voltar para a chave da Oracle

**5. Replicação com chave do cliente:** Edit → Cross AD or Region Replication → ativar
- A demo usou a mesma região e outro AD (não havia chave na região remota)
- Encrypt using customer-managed keys → informar o OCID da chave da réplica (pode ser a mesma chave ou outra, como a demokey2): Identity & Security → Vault → Master encryption keys → copiar o OCID → colar → Update
- A replicação funciona ✅

**Customer-managed keys: Object Storage x Block Volume**

| | Object Storage (17.16) | Block Volume (esta demo) |
|---|---|---|
| Tipo de chave | AES | AES (RSA não funciona) |
| Nome do serviço na policy | objectstorage-<região> | blockstorage |
| Permissão | use keys | use keys |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Sobre a divergência: as demos costumam ter sido gravadas depois das aulas teóricas, então o comportamento atual provavelmente é o da demo (replicação suportada com chave do cliente). Na prova, leia a pergunta com calma: se ela citar explicitamente o requisito de informar a chave da réplica, a resposta é que é suportado. Se for uma afirmação genérica copiada da aula teórica, pode estar esperando "não suportado". Vale conferir na documentação atual da OCI antes do exame, e anotar isso na lista de pares confusos.

E perceba como os nomes dos serviços mudam nas policies: objectstorage-<região> no Object Storage, blockstorage no Block Volume. Erros de digitação nesses nomes são uma causa comum de "permissão negada".
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Criptografia do volume: chave da Oracle (padrão) ou chave do cliente (Vault).
- O Block Volume só aceita chaves AES.
- O serviço precisa de uma policy: allow service blockstorage to use keys in compartment <x>.
- A chave pode ser trocada depois, pelo Edit.
- ⚠️ Divergência: as aulas 19.12 e 19.17 dizem que a replicação não é suportada com customer-managed keys, mas esta demo mostra que agora é, informando o OCID da chave da réplica.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que tipo de chave o Block Volume aceita?
2. Por que a primeira tentativa de criar o volume falhou?
3. Escreva a policy que permite ao Block Volume usar as chaves de um compartment.
4. Dá para trocar a chave de um volume depois de criado?
5. O que a demo precisou informar para ativar a replicação de um volume com chave do cliente?
6. Qual é a diferença entre o nome do serviço na policy do Object Storage e na do Block Volume?
## Referências
- Documentação oficial da OCI: link da página relacionada
