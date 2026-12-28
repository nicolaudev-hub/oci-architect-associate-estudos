# Módulo 10 · Aula 09 — Private Views

> 📅 Data: 2026-12-28 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Uma private view é uma coleção de zonas DNS privadas. Todo resolver de VCN já vem com uma view padrão, mas você pode criar outras views e ligá-las a vários resolvers. É assim que os dados de DNS privado são compartilhados entre VCNs diferentes: as zonas de uma view passam a ser resolvidas em todas as VCNs cujo resolver tem essa view.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que é uma private view:** um agrupamento lógico de zonas DNS privadas.

**As regras**

| Regra | Detalhe |
|---|---|
| Uma zona → uma view | Cada zona pertence a uma única view |
| Uma view → vários resolvers | A mesma view pode ser usada por vários resolvers |
| Todo resolver tem uma view padrão | Ela sempre existe, e dá para adicionar zonas nela |
| Views extras | Você pode criar views e ligá-las ao resolver, além da padrão |

**Para que serve ligar uma view a um resolver:** fazer as zonas daquela view serem resolvidas na VCN do resolver. Com isso, uma view compartilhada permite que várias VCNs enxerguem os mesmos registros.

**Exemplo: compartilhando nomes entre duas VCNs**

    View "lab-compartilhado" (zona lab.internal: osrm, backend...)
       ├── ligada ao resolver da VCN-A → a VCN-A resolve osrm.lab.internal
       └── ligada ao resolver da VCN-B → a VCN-B também resolve
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Repare que é a mesma ideia do "um para muitos" de outros recursos que você já viu: uma route table servindo várias subnets, uma security list em várias subnets, um NSG em várias VNICs. Aqui, uma view serve vários resolvers. Só não vale o inverso: uma zona não pode estar em duas views, assim como uma subnet não pode ter duas route tables.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Private view = coleção de zonas privadas.
- Cada zona pertence a uma única view.
- Uma view pode ser ligada a vários resolvers.
- Todo resolver tem uma view padrão, e aceita views extras.
- O objetivo das views extras é compartilhar dados de DNS privado entre VCNs.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é uma private view?
2. Uma zona pode pertencer a duas views? E uma view pode ser usada por dois resolvers?
3. O que todo resolver de VCN já tem por padrão?
4. Para que serve criar uma view e ligá-la a resolvers de outras VCNs?
## Referências
- Documentação oficial da OCI: link da página relacionada
