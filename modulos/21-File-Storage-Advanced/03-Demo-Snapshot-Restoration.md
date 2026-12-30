# Módulo 21 · Aula 03 — Demo: criar um snapshot e restaurar

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo cria um snapshot de um file system e mostra que restaurar é só copiar. O snapshot aparece como uma pasta oculta, .snapshot/<nome>, com a mesma estrutura do file system no momento do snapshot. Depois de alterar um arquivo por engano, basta copiar a versão antiga de dentro do .snapshot de volta para o lugar dela. Dá para fazer isso com um arquivo ou com uma pasta inteira.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **1. Preparar dados na instância** (com o file system já montado)

    sudo mkdir snapdir01
    sudo chmod 777 snapdir01
    echo "test 01" > snapdir01/demo01.txt
    echo "test 02" > snapdir01/demo02.txt
    echo "test 03" > snapdir01/demo03.txt

**2. Criar o snapshot:** File Systems → o file system → aba Snapshots → Create snapshot
- Nome: Snapshot-demo
- Expiration time: opcional (o snapshot é apagado automaticamente na data)
- Tags (opcional)
- Resource lock: no lock, delete (impede apagar) ou full (impede qualquer mudança)
- Create

**3. Ver o snapshot na instância**
- ls não mostra nada novo, porque a pasta começa com ponto (oculta)
- tree -a (ou ls -a) mostra:

    .snapshot/
    └── Snapshot-demo/
        └── snapdir01/
            ├── demo01.txt
            ├── demo02.txt
            └── demo03.txt

**4. Restaurar um arquivo alterado por engano**

    echo "change for demo" > snapdir01/demo01.txt         # a mudança errada
    cat .snapshot/Snapshot-demo/snapdir01/demo01.txt      # a versão antiga continua lá
    cp .snapshot/Snapshot-demo/snapdir01/demo01.txt snapdir01/demo01.txt
    cat snapdir01/demo01.txt                              # conteúdo original de volta ✅

**5. Restaurar uma pasta inteira**

    cp -ra .snapshot/Snapshot-demo/snapdir01 ./snapdir-copy

- -r copia as subpastas. -a preserva as permissões, os donos e as datas
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
A pasta .snapshot é somente leitura: você pode copiar de lá, mas não alterar. É isso que garante que a "foto" continue confiável. E como a restauração é só um cp, ela pode ser feita pelo próprio usuário, sem abrir chamado para a equipe de infra.

O cp -a, que a demo usou, é um detalhe que vale levar para o estágio: restaurar arquivos com um cp comum muda o dono e a data dos arquivos para quem está copiando, o que pode quebrar permissões de aplicações. Com o -a, tudo é preservado.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Os snapshots são criados na aba Snapshots do file system.
- Opções: nome, data de expiração (opcional), tags e resource lock.
- O snapshot aparece como uma pasta oculta, .snapshot/<nome>, na raiz do file system.
- A estrutura do snapshot é igual à do file system no momento em que ele foi criado.
- Restaurar = copiar os arquivos ou pastas de dentro do .snapshot.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde se cria um snapshot de um file system?
2. Que opções existem na criação de um snapshot?
3. Por que o snapshot não apareceu com um ls simples?
4. Como restaurar um arquivo que foi alterado por engano?
5. Para que servem as opções -r e -a do cp, na restauração de uma pasta?
## Referências
- Documentação oficial da OCI: link da página relacionada
