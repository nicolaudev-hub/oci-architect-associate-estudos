# Módulo 15 · Aula 08 — Demo: Multipart Uploads

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo mostra que o multipart muitas vezes acontece sozinho. O console divide automaticamente arquivos acima de 64 MB, e a OCI CLI, acima de 128 MB. Também mostra como controlar o processo pela CLI: com --part-size (o tamanho de cada parte) e --parallel-upload-count (quantas partes sobem ao mesmo tempo). E ensina a reconhecer um objeto enviado em partes pelo checksum.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Multipart automático**

| Ferramenta | Divide automaticamente acima de |
|---|---|
| Console | 64 MB |
| OCI CLI | 128 MB |

- Arquivo de 100 MB pela CLI → uma parte só
- Arquivo de 130 MB pela CLI → dividido em 2 partes, automaticamente

**2. Como saber se o objeto foi enviado em partes**

| Upload | Campo do checksum | Formato |
|---|---|---|
| Normal | opc-content-md5 | O hash MD5 |
| Multipart | opc-multipart-md5 | O hash, seguido de - e o número de partes (ex.: ...-2) |

**3. Escolher o tamanho das partes**

    oci os object put -ns <namespace> -bn <bucket> --file 100mbfile.bin --part-size 30

- --part-size em MB, de 10 MB a 50 GB (para 50 GB, converta para MB)
- 100 MB com partes de 30 → 4 partes (30 + 30 + 30 + 10)
- Funciona mesmo abaixo do limite automático: a demo forçou o multipart num arquivo de 100 MB

**4. Escolher o paralelismo**

    oci os object put -ns <namespace> -bn <bucket> --file 10gbfile.bin --parallel-upload-count 10

| Situação | Uploads paralelos |
|---|---|
| Padrão, arquivo único | 3 |
| Padrão, upload em massa (bulk) | 10 |
| Máximo | 1.000 |

- O número ideal depende da banda do link e da capacidade da máquina de lidar com muitas conexões
- A demo provou o efeito contando as conexões abertas com o Object Storage: 3 conexões com o padrão, mais conexões com 10
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare num detalhe: num objeto multipart, o opc-multipart-md5 não é o MD5 do arquivo inteiro (é calculado a partir das partes). Então, se você comparar com um md5sum do arquivo local, os valores não vão bater, e isso não quer dizer que o arquivo está corrompido. Para conferir a integridade, compare o arquivo baixado com o original (ou use os checksums adicionais da aula 15.6).

E a forma como a demo contou as conexões é uma ferramenta de troubleshooting de rede no Linux que vale ter na manga. Algo como:

    ss -tn state established | grep 443

Mostra as conexões TCP abertas na porta 443 (HTTPS).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Multipart automático: console acima de 64 MB, CLI acima de 128 MB.
- Objeto multipart: o checksum vem em opc-multipart-md5, terminando em -<número de partes>.
- --part-size: em MB, de 10 MB a 50 GB.
- --parallel-upload-count: padrão 3 (arquivo único) ou 10 (bulk). Máximo 1.000.
- Mais paralelismo só ajuda se a banda e a máquina aguentarem.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. A partir de que tamanho o console faz o multipart automaticamente? E a CLI?
2. Como saber, pelo checksum, que um objeto foi enviado em partes?
3. Um arquivo de 100 MB enviado com --part-size 30 vira quantas partes?
4. Quais são os valores mínimo e máximo do --part-size?
5. Qual é o paralelismo padrão num upload de arquivo único? E num upload em massa? E o máximo?
6. Por que aumentar o --parallel-upload-count nem sempre deixa o upload mais rápido?
## Referências
- Documentação oficial da OCI: link da página relacionada
