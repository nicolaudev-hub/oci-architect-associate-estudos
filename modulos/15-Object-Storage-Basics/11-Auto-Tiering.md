# Módulo 15 · Aula 11 — Auto-Tiering

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O auto-tiering deixa a OCI decidir o tier de cada objeto com base no uso: objetos pouco acessados descem do Standard para o Infrequent Access, e voltam para o Standard se passarem a ser acessados de novo. É ativado por bucket, não tem custo e, diferente de mover os objetos à mão, não gera taxa de leitura quando o objeto movido é acessado. Vale para objetos maiores que 1 MiB.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**

    Standard  ──(pouco acesso)──▶  Infrequent Access
       ▲                                │
       └──────(volta a ser acessado)────┘

- A OCI monitora o padrão de acesso dos objetos
- Move só entre Standard e Infrequent Access (o Archive não entra no auto-tiering)
- Só objetos maiores que 1 MiB
- Ativado no nível do bucket (e só em buckets com default tier Standard, aula 15.5)

**Custos**
- O recurso é gratuito
- Sem taxa de leitura para objetos movidos pelo auto-tiering
- O custo de armazenamento é proporcional ao tempo em cada tier

**Benefício**
- Evita escrever regras de lifecycle complexas ou adivinhar o melhor tier

**Casos de uso**
- Aplicações novas, sem um padrão de acesso conhecido
- Dados com padrões de acesso que mudam

**Auto-tiering x lifecycle policy**

| | Auto-tiering | Lifecycle policy (aula 15.13) |
|---|---|---|
| Quem decide | A OCI, pelo uso real | Você, por regras (idade do objeto, prefixo) |
| Tiers | Standard ↔ Infrequent Access | Pode ir para o Archive e também apagar objetos |
| Volta para o Standard? | Sim, automaticamente | Não |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Para os backups do lab, o padrão de acesso é bem previsível: você grava e quase nunca lê. Nesse caso, uma lifecycle policy com regras claras (por exemplo, "apagar depois de 30 dias") costuma ser melhor que o auto-tiering, porque você sabe de antemão o que vai acontecer.

O auto-tiering brilha quando você não sabe o padrão, como os arquivos do GPS que os usuários acessam (alguns mapas são muito usados, outros quase nunca). E o fato de ele não cobrar a taxa de leitura resolve a principal desvantagem do Infrequent Access.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Auto-tiering = Standard ↔ Infrequent Access, conforme o padrão de acesso.
- Ativado por bucket, só em buckets Standard.
- Só objetos maiores que 1 MiB.
- Gratuito, sem taxas de leitura, com armazenamento proporcional.
- Casos de uso: padrão de acesso desconhecido ou que muda.
- Não move para o Archive. Para isso, use uma lifecycle policy.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que o auto-tiering faz, e entre quais tiers ele move os objetos?
2. Em que nível ele é ativado, e em que tipo de bucket?
3. Qual é o tamanho mínimo de objeto que ele move?
4. Quanto custa o auto-tiering? Há taxa de leitura nos objetos movidos?
5. Cite dois casos de uso.
6. Qual é a diferença entre o auto-tiering e uma lifecycle policy?
## Referências
- Documentação oficial da OCI: link da página relacionada
