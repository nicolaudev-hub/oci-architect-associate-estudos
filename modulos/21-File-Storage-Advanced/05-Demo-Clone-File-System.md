# Módulo 21 · Aula 05 — Demo: clonar um file system

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo clona um file system a partir de um snapshot, compara os campos de clone no file system novo e no original, e monta o clone na mesma instância. Duas lições importantes: o clone não vem exportado (é preciso criar um export para ele) e, enquanto o clone estiver ligado (attached) ao file system pai, o pai não pode ser apagado. Para os dois ficarem independentes, o clone pode ser desligado (detached).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar o clone:** File system → aba Snapshots → Snapshot-demo → Actions → Clone
- Nome: FileSystem-cloned → compartment → criptografia (mantida) → snapshot policy (nenhuma) → Create
- A aba Clones do file system mostra os clones existentes

**2. Comparar os campos de clone**

| Campo | FileSystem-cloned (o clone) | FileSystem-demo01 (o original) |
|---|---|---|
| Hydration | In progress (copiando os metadados) | Complete |
| Source snapshot | Snapshot-demo | Nenhum (criado à mão) |
| Parent file system | FileSystem-demo01 | Nenhum |
| Clone root | False | True (é a raiz da árvore) |
| Descendants | False | True (foi clonado) |
| Clone attached status | Attached (ligado ao pai) | Não se aplica (é a raiz) |
| Clone count | 0 | 1 |

**3. A regra do "attached"**
- Enquanto o clone estiver attached, o file system pai não pode ser apagado
- O clone pode ser detached a qualquer momento, e aí passa a funcionar de forma independente

**4. Exportar e montar o clone**
- O clone não vem com export: FileSystem-cloned → Exports → Create export → export path /FileSystem-cloned → as mesmas opções → mount target: o mesmo MountTarget-demo01 (um mount target serve vários file systems, 20.3) → Create
- Mount commands → copiar → rodar na instância:

    sudo mkdir -p /mnt/FileSystem-cloned
    sudo mount <IP>:/FileSystem-cloned /mnt/FileSystem-cloned
    tree -a /mnt

- Resultado: os dois file systems montados, com os mesmos arquivos. Até a estrutura do .snapshot aparece no clone  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
A regra do "attached" faz sentido quando você lembra da aula 21.4: o clone não copiou os dados, ele aponta para os dados do pai. Se o pai fosse apagado, o clone perderia os dados em comum. Por isso, a OCI bloqueia a exclusão até o clone ser detached, o que faz ele copiar o que precisa e ficar independente.

É o mesmo tipo de proteção do volume group (19.16): a OCI impede que você apague algo de que outro recurso depende.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O clone é criado a partir de um snapshot: Snapshot → Actions → Clone.
- O clone precisa de um export próprio para ser montado.
- Um mesmo mount target pode exportar o original e o clone.
- Clone attached = o file system pai não pode ser apagado.
- O clone pode ser detached para ficar independente.
- No pai: clone root true, descendants true, clone count = número de clones.
- No clone: parent file system e source snapshot preenchidos.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. De onde se inicia a criação de um clone de file system?
2. Depois de criado, o clone já pode ser montado? O que falta?
3. Na demo, quais eram os valores de clone root e descendants no file system original?
4. O que significa "clone attached status: attached"?
5. Por que não dá para apagar o file system pai enquanto o clone estiver attached?
6. Como fazer o clone funcionar de forma independente do pai?
## Referências
- Documentação oficial da OCI: link da página relacionada
