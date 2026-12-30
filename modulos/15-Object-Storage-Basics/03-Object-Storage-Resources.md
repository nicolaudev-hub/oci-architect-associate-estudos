# Módulo 15 · Aula 03 — Recursos do Object Storage

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O Object Storage se organiza em três níveis: o namespace (um por tenancy, o contêiner de mais alto nível), os buckets (contêineres lógicos) e os objetos (os dados + os seus metadados). A estrutura é plana, sem pastas de verdade, mas dá para simular pastas com prefixos no nome do objeto, usando barras.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os 3 recursos**

| Recurso | O que é | Regra |
|---|---|---|
| Namespace | O contêiner de mais alto nível para todos os buckets e objetos | Cada tenancy recebe um único namespace na criação da conta |
| Bucket | O contêiner lógico dos objetos | O nome precisa ser único na região, dentro da tenancy |
| Objeto | Os dados guardados + os metadados | Fica dentro de um bucket |

**Nome de bucket: único por região**
- Um bucket chamado demo-bucket em Mumbai impede outro com o mesmo nome em Mumbai
- Mas você pode criar um demo-bucket em Hyderabad

**Formato do endpoint**

    https://objectstorage.<região>.oraclecloud.com/n/<namespace>/b/<bucket>/o/<objeto>

- /n/ → namespace (ex.: ociarchassociate)
- /b/ → bucket (ex.: training)
- /o/ → objeto (ex.: oci.jpg)
- Mnemônico: n-b-o, do maior para o menor

**Estrutura plana e prefixos**
- Dentro do namespace, buckets e objetos ficam numa hierarquia plana (não existem pastas de verdade)
- Para simular pastas, use barras no nome do objeto: training/oci/oci.jpg
- Aqui, training/oci/ é o prefixo e oci.jpg é o nome "visível"
- Vantagens dos prefixos:
  - Apagar ou baixar em massa todos os objetos com um prefixo (pela CLI ou API)
  - O console mostra os objetos numa visão hierárquica, como pastas
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Prefixos são a forma natural de organizar os backups do lab, por exemplo:

    backups/gps/2026-12-30/dados.tar.gz
    backups/grafana/2026-12-30/grafana.db

Assim, dá para baixar ou apagar todos os backups do GPS de uma vez, e as regras de lifecycle (aula 15.13) podem agir só num prefixo, como "apagar backups/ com mais de 30 dias".

Um cuidado com o repositório público: o namespace identifica a sua tenancy. Ele não é uma senha, mas, assim como os OCIDs e os IPs, é melhor não publicá-lo. Nos resumos e scripts, use <namespace> no lugar do valor real.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Um namespace por tenancy, atribuído na criação da conta.
- Nome do bucket: único por região, dentro da tenancy (pode se repetir em outra região).
- Objeto = dados + metadados.
- A hierarquia é plana. As "pastas" são prefixos com /.
- Endpoint: /n/namespace/b/bucket/o/objeto.
- Prefixos permitem operações em massa (bulk delete e bulk download) pela CLI ou API.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é o namespace, e quantos uma tenancy tem?
2. Você pode ter dois buckets com o mesmo nome na mesma tenancy? Em que condição?
3. Monte o endpoint do objeto foto.png, no bucket fotos, no namespace meunamespace, na região sa-saopaulo-1.
4. A hierarquia do Object Storage tem pastas de verdade? Como elas são simuladas?
5. Quais são as vantagens de usar prefixos?
## Referências
- Documentação oficial da OCI: link da página relacionada
