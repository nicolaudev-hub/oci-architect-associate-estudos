# Módulo 19 · Aula 03 — Demo: redimensionar o volume e estender a partição

> 📅 Data: 2026-12-30 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A demo aumenta dois volumes com a instância ligada: um block volume (100 → 150 → 200 GB) e o boot volume (47 → 80 GB). Ela mostra as três camadas que precisam crescer: o volume (no console), a partição (parted) e o sistema de arquivos (xfs_growfs). No boot volume de uma platform image, o utilitário oci-growfs faz a partição e o sistema de arquivos de uma vez.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Parte 1: block volume (sdb)**

1. Console: volume → Edit → tamanho 100 → 150 → Update
- A OCI mostra na hora um comando de rescan, para o Linux enxergar o tamanho novo sem reiniciar → copiar

2. Na VM: colar o comando de rescan → lsblk → o disco aparece com 150 GB ✅
- Sem partição ainda, só isso já basta

3. A demo criou a partição, o sistema de arquivos e montou (como na 18.8). Depois, aumentou de novo, 150 → 200 GB, e rodou o rescan

4. Agora há uma diferença entre as camadas:

| Camada | Tamanho | Comando para ver |
|---|---|---|
| Volume (disco) | 200 GB | lsblk |
| Partição | 150 GB | lsblk / parted print |
| Sistema de arquivos | 150 GB | df -h |

5. Estender a partição:

    sudo parted /dev/oracleoci/oraclevdb
    (parted) print          # aviso: o tamanho não bate → Fix
    (parted) resizepart 1 100%
    (parted) print
    (parted) quit

- Fix: move a cópia da tabela GPT, que fica no fim do disco, do "fim antigo" para o "fim novo"
- O aviso de partição montada e em uso não é problema para o parted
- O parted mostra em GB (215) e o lsblk em GiB (200): é a diferença de unidades

6. Estender o sistema de arquivos (XFS):

    sudo xfs_growfs /dev/oracleoci/oraclevdb1
    df -h        # agora com o tamanho novo ✅

**Parte 2: boot volume**
1. Console: boot volume → Edit → 47 → 80 GB → Update → copiar o comando de rescan
2. Na VM: rescan → lsblk mostra 80 GB
3. Nas platform images (Oracle Linux), um único comando faz a partição e o sistema de arquivos:

    sudo /usr/libexec/oci-growfs

- Responde "yes" → a raiz (/) passou de 29,5 para 63 GB no df -h ✅  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O comando de cada sistema de arquivos para crescer é diferente, e trocar um pelo outro dá erro:

| Sistema de arquivos | Comando para crescer | Onde aparece |
|---|---|---|
| XFS | xfs_growfs <ponto de montagem ou partição> | Padrão no Oracle Linux |
| ext4 | resize2fs <partição> | Padrão no Ubuntu (o seu lab) |

No Ubuntu da OCI, não existe o oci-growfs. O equivalente para o boot volume é:

    sudo growpart /dev/sda 1
    sudo resize2fs /dev/sda1

(confira antes com lsblk qual é o disco e a partição da raiz, porque os nomes podem mudar). E o Ubuntu de nuvem costuma ter o cloud-init com o módulo growpart, que estende a raiz automaticamente no boot.

Para saber qual sistema de arquivos um disco usa, antes de escolher o comando: lsblk -f ou df -T.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O resize pode ser feito com a instância ligada (online), tanto no block volume quanto no boot volume.
- Depois do Update, o console mostra o comando de rescan.
- Três camadas: volume (console) → partição (parted resizepart) → sistema de arquivos (xfs_growfs ou resize2fs).
- O parted pede "Fix" para mover a tabela GPT para o novo fim do disco.
- Boot volume de platform image Oracle Linux: oci-growfs faz tudo de uma vez.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que o console mostra logo depois de você aumentar o tamanho de um volume?
2. Depois do rescan, por que o df -h ainda mostrava 150 GB?
3. Para que serve a opção "Fix" do parted nesse caso?
4. Qual comando estende uma partição no parted? E um sistema de arquivos XFS?
5. O que o oci-growfs faz, e em que tipo de imagem ele existe?
6. Que comandos você usaria no Ubuntu para estender a raiz?
## Referências
- Documentação oficial da OCI: link da página relacionada
