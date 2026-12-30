# Módulo 19 · Aula 11 — Backup x Clone

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Backup e clone fazem cópias point-in-time de um volume, mas servem para coisas diferentes. O backup é mais lento, mais barato (fica no Object Storage), pode ter retenção e gera vários volumes novos na restauração. É a ferramenta de continuidade do negócio e de compliance. O clone fica pronto em segundos, custa mais (é um block volume normal), não expira e é ideal para duplicar um ambiente e testar.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Backup x Clone: a tabela da prova**

| | Backup | Clone |
|---|---|---|
| O que gera | Uma cópia point-in-time, da qual se restauram vários volumes novos | Uma única cópia point-in-time, já como volume |
| Processo | Backup + restauração | Direto, sem backup nem restauração |
| Tempo | Minutos, às vezes horas | Segundos |
| Onde fica | Object Storage | Block Volume |
| Custo | Menor | Maior (é um volume normal) |
| Expiração | Por policy: expira. Manual: não expira | Não expira (é um volume normal) |
| Onde pode ficar (19.7 e 19.9) | Restaurado em qualquer AD, ou copiado para outra região | No mesmo AD da origem |
| Volume groups | ✅ Backup de volume groups | ✅ Clone de volume groups |
| Uso | Continuidade do negócio, compliance e requisitos regulatórios (os dados não mudam com o tempo) | Duplicar um ambiente rapidamente para testes |

**Mnemônico**
- Backup = seguro: guardado, barato, para o dia do problema
- Clone = gêmeo: pronto na hora, para trabalhar ao lado  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
No seu plano para a migração do GPS, os dois entram em momentos diferentes:
1. Antes de começar: um backup manual do boot volume da A1, guardado como "seguro" (barato, não expira).
2. Para testar: um clone, para criar uma VM de teste idêntica e fazer a migração ali.
3. Depois de testar: apagar o clone (ele custa como um volume) e manter o backup até ter certeza de que a migração funcionou.

Essa combinação também é uma boa resposta para entrevista: "uso o clone para testar mudanças num ambiente idêntico e o backup como ponto de restauração".

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Backup: lento, barato, no Object Storage, restaura vários volumes.
- Clone: segundos, mais caro, no Block Volume, uma cópia só.
- Backups por policy expiram. Manuais e clones não expiram.
- Os dois funcionam com volume groups.
- Compliance e continuidade → backup. Ambiente de teste rápido → clone.
- O clone fica no mesmo AD. O backup pode ser restaurado em outro AD ou copiado para outra região.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença de tempo entre um backup e um clone?
2. Por que o backup custa menos que o clone?
3. Quais deles expiram?
4. De um backup, quantos volumes podem ser restaurados? E um clone gera quantas cópias?
5. Para atender a um requisito de compliance, qual você usaria? E para criar rapidamente um ambiente de testes?
6. Os dois funcionam com volume groups?
## Referências
- Documentação oficial da OCI: link da página relacionada
