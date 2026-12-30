# Módulo 18 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-30 · ⏱️ Duração: 1 min

## Resumo em 3 linhas
O módulo 18 apresenta o Block Volume, o armazenamento em bloco da OCI. Ele funciona como discos virtuais que você anexa às instâncias, como um HD ou SSD externo ligado a um computador. O caminho do módulo: o que é o serviço, os tipos de attachment (como o disco é conectado à VM), os tipos de acesso (leitura e escrita, compartilhado ou não), os boot volumes e o desempenho, inclusive o ajuste automático (dynamic performance scaling).


## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Mapa do módulo**

| Tema | O que vem |
|---|---|
| Visão geral | O que é o Block Volume e para que serve |
| Attachment types | Como o volume é conectado à instância: iSCSI ou paravirtualizado |
| Access types | Leitura e escrita, somente leitura, compartilhado entre várias instâncias |
| Boot volumes | O disco do sistema operacional da instância |
| Desempenho | Níveis de desempenho e o ajuste dinâmico |

**Lembrando os três tipos de armazenamento (15.1)**

| Tipo | Na OCI | Analogia |
|---|---|---|
| Bloco | Block Volume e boot volume | Um HD ligado a um computador |
| Arquivo | File Storage | Uma pasta compartilhada na rede |
| Objeto | Object Storage | Um depósito de arquivos acessado por URL |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Você já usa block volumes sem perceber: o boot volume das suas VMs na OCI é um. E o trabalho com discos no estágio (adicionar, particionar, formatar, montar) é o mesmo que as demos vão mostrar. A diferença é que, na nuvem, o "disco novo" é criado com alguns cliques, e você só precisa ligá-lo no Linux.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Block Volume = disco virtual anexado a uma instância.
- Dois tipos de attachment: iSCSI e paravirtualizado.
- O boot volume também é um block volume (o disco do sistema).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é um Block Volume, e qual é a diferença dele para o Object Storage?
2. Quais são os dois tipos de attachment que o módulo vai mostrar?
3. O boot volume de uma instância é um tipo de block volume?
## Referências
- Documentação oficial da OCI: link da página relacionada
