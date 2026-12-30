# Módulo 21 · Aula 04 — Clones do file system

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
Um clone do File Storage é um file system novo criado a partir de um snapshot de outro file system. No momento da criação, ele é idêntico ao snapshot. Depois, os dois evoluem de forma independente. O clone não copia os dados do file system original (o "pai"): ele aponta para os dados que os dois têm em comum, por isso é criado rápido e ocupa pouco espaço. O clone já pode ser usado enquanto copia os metadados em segundo plano (hydration).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Um file system novo, criado a partir de um snapshot
- Com snapshots tirados regularmente, dá para criar clones do file system como ele era em vários momentos
- Na criação, os dados do clone são idênticos aos do snapshot
- Depois, as mudanças no clone não vão para o original, e as mudanças no original não vão para o clone
- ⚠️ O clone não copia nem move os dados: ele referencia o file system pai para os dados em comum

**Os conceitos do clone**

| Conceito | Significado |
|---|---|
| Source snapshot | O snapshot usado como "planta" do clone |
| Parent file system | O file system que tem os dados referenciados por um ou mais clones |
| Hydration | Indica se o clone ainda está copiando os metadados da origem. O clone pode ser usado durante a hydration |
| Clone root | Indica se o file system é a raiz de uma árvore de clones |
| Descendants | Indica se o file system já foi clonado |
| Clone tree | Um grupo de clones que descendem do mesmo file system raiz |

**Exemplo do slide**

    ociarcassfilesystem (parent)
          ↓ snapshot: 22AprilSnapshot
          ↓ clone
    clonedfilesystem → hydration em andamento, clone root: false, descendants: false

**Clone do File Storage x clone do Block Volume**

| | File Storage | Block Volume (19.9) |
|---|---|---|
| Criado a partir de | Um snapshot | O volume diretamente |
| Os dados são copiados? | Não: o clone referencia o file system pai | Sim: cópia profunda, disco a disco |
| Em segundo plano | Hydration (cópia dos metadados) | Cópia dos dados (até 30 minutos) |
| Pode usar logo? | Sim, durante a hydration | Sim, quando fica Available |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O clone de file system é ótimo para ambientes de teste: a partir de um snapshot de produção, você cria em segundos um file system de teste com os mesmos dados, sem duplicar o espaço. Ele só cresce com o que for alterado no teste. É a mesma técnica copy-on-write dos snapshots (21.2), aplicada a um file system gravável.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Clone do File Storage = um file system novo, a partir de um snapshot.
- Depois da criação, o clone e o original são independentes.
- O clone não copia os dados: referencia o file system pai.
- Hydration = cópia dos metadados da origem. O clone pode ser usado durante.
- Parent file system, clone root, descendants e clone tree.
- Não confunda com o clone do Block Volume, que é uma cópia completa disco a disco.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. A partir de que um clone do File Storage é criado?
2. As mudanças feitas no clone aparecem no file system original? E o contrário?
3. O clone copia os dados do file system pai? Como ele acessa os dados em comum?
4. O que é a hydration, e o clone pode ser usado durante ela?
5. O que significam clone root, descendants e clone tree?
6. Qual é a principal diferença entre o clone do File Storage e o clone do Block Volume?
## Referências
- Documentação oficial da OCI: link da página relacionada
