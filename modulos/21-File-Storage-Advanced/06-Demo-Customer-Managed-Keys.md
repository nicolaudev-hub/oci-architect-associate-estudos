# Módulo 21 · Aula 06 — Demo: criptografia com Customer Managed Keys

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo troca a criptografia de um file system existente, de uma chave da Oracle para uma chave do cliente (no Vault). O padrão é o mesmo do Object Storage e do Block Volume (chave AES + permissão para o serviço), com duas diferenças. O File Storage exige também um dynamic group com os file systems. E o console não filtra as chaves pelo algoritmo, então cabe a você escolher uma AES, senão dá erro.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Ver a criptografia atual:** File system → Details → Encryption → Oracle-managed key
- Para trocar: Actions → Edit master encryption key. Antes, é preciso preparar as permissões (a documentação mostra os passos)

**2. Dynamic group com os file systems:** Identity & Security → Domains → domínio → Dynamic groups → Create
- Nome: Encrypted-FSS → descrição: file systems que usam customer-managed keys
- Regra com o compartment dos file systems. Na forma, algo como:

    ALL {resource.type = 'filesystem', resource.compartment.id = '<OCID-do-compartment>'}

**3. Policy:** Policies → Service-Vault-Access → editor manual. Na forma, algo como:

    Allow service FssOc1Prod to use keys in compartment OCI-AA-Demos

- FssOc1Prod = o serviço File Storage. O "1" indica o realm da tenancy (1 = a nuvem pública comercial)
- A documentação também traz uma linha para o dynamic group usar as chaves (confira a forma exata lá)

**4. Escolher a chave:** Vault → demo-vault → Master encryption keys
- Havia duas chaves: uma RSA e uma AES
- ⚠️ O File Storage não aceita RSA, e o console não filtra as chaves pelo algoritmo: escolha a AES, ou dá erro

**5. Trocar a chave:** File system → Actions → Edit master encryption key → Encrypt using customer-managed keys → vault → chave AES → Update
- A seção Encryption passa a mostrar o OCID da chave usada

**Customer-managed keys nos três serviços**

| | Object Storage (17.16) | Block Volume (19.18) | File Storage (esta demo) |
|---|---|---|---|
| Tipo de chave | AES | AES | AES |
| O console filtra as chaves? | Sim, só mostra AES | (só AES funciona) | Não: você precisa escolher a AES |
| Nome do serviço na policy | objectstorage-<região> | blockstorage | FssOc1Prod |
| Dynamic group? | Não | Não | Sim, com os file systems |
| Onde trocar | Assign key | Edit | Edit master encryption key |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
A tabela comparativa vale ouro para a prova: os três serviços seguem a mesma ideia (chave AES no Vault + permissão para o serviço), mas cada um tem um detalhe próprio. As perguntas de prova costumam explorar exatamente esses detalhes, como o nome do serviço na policy ou a necessidade do dynamic group.

E perceba que os nomes de serviço não seguem um padrão único (objectstorage-<região>, blockstorage, FssOc1Prod). Na vida real, ninguém decora isso: a documentação e as próprias mensagens de erro da OCI mostram o nome certo, como vimos na demo 15.14.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- File Storage com chave do cliente: dynamic group dos file systems + policy para o serviço FssOc1Prod usar as chaves.
- O "1" em FssOc1Prod é o realm (1 = nuvem pública comercial).
- Só chaves AES. O console não filtra as RSA.
- Para trocar a chave: Actions → Edit master encryption key.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde se troca a chave de criptografia de um file system?
2. Que dois recursos de IAM a demo precisou criar antes de trocar a chave?
3. O que representa o "1" no nome do serviço FssOc1Prod?
4. Que tipo de chave o File Storage aceita? O console ajuda nessa escolha?
5. Qual é a diferença entre o File Storage e o Object Storage na configuração das chaves do cliente?
## Referências
- Documentação oficial da OCI: link da página relacionada
