# Módulo 21 · Aula 02 — Snapshots do file system

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
Um snapshot é uma visão consistente e point-in-time do file system, acessível dentro do próprio file system, na pasta .snapshot/<nome-do-snapshot>. Ele é econômico: no começo, não ocupa espaço nenhum, porque aponta para os dados originais em vez de copiá-los. Só as diferenças que surgirem depois são cobradas.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **O que é**
- Proteção de dados do file system
- Visão consistente do file system num momento (point-in-time)
- Acessível na raiz do file system, em .snapshot/<nome>

**Exemplo do slide**
- Snapshot criado no console: 22AprilSnapshot
- Na instância, dentro do ponto de montagem:

    cd /mnt/meufs
    ls .snapshot/
    # 22AprilSnapshot

**Custo: só as diferenças**
- No começo, o snapshot não ocupa espaço extra: ele referencia os dados originais, sem duplicá-los
- O uso é medido pelas diferenças em relação aos dados do snapshot
- Se nada mudou no file system desde o último snapshot, o snapshot novo não ocupa mais espaço
- Benefício: custo baixo

**Snapshot (File Storage) x backup (Block Volume)**

| | Snapshot do File Storage | Backup do Block Volume |
|---|---|---|
| Onde fica | Dentro do próprio file system (.snapshot) | No Object Storage, separado do volume |
| Espaço inicial | Zero (só referencia os dados) | O tamanho dos dados copiados |
| Como recuperar um arquivo | Copiar da pasta .snapshot | Restaurar o backup como um volume novo |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O snapshot funciona com uma técnica chamada copy-on-write (ou redirect-on-write): o snapshot é uma lista de "ponteiros" para os blocos de dados. Quando um arquivo muda, só o bloco alterado é gravado de novo, e o snapshot continua apontando para o bloco antigo. É o mesmo princípio dos snapshots do ZFS, do Btrfs e do LVM no Linux, e das camadas das imagens Docker.

Um alerta importante: como o snapshot fica dentro do próprio file system, ele protege contra apagar um arquivo por engano, mas não contra a perda do file system inteiro. Para isso, existe a replicação (aulas 21.9 e 21.10).

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Snapshot = visão consistente, point-in-time, do file system.
- Fica na raiz do file system, em .snapshot/<nome>.
- No começo, não ocupa espaço adicional.
- Cobrança só pelas diferenças desde o snapshot.
- Nada mudou desde o último snapshot = o novo snapshot não ocupa mais espaço.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é um snapshot do File Storage?
2. Onde os snapshots ficam acessíveis num file system montado?
3. Quanto espaço um snapshot ocupa no momento em que é criado? Por quê?
4. Como o uso de um snapshot é medido?
5. Se nada mudou desde o último snapshot, quanto espaço um snapshot novo ocupa?
6. Por que o snapshot não protege contra a perda do file system inteiro?
## Referências
- Documentação oficial da OCI: link da página relacionada
