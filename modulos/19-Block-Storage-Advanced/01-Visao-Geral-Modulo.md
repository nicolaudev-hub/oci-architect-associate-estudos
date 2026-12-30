# Módulo 19 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O módulo 19 aprofunda o Block Volume nas operações do dia a dia e na proteção dos dados. O caminho: aumentar o tamanho de um volume, fazer backups e clones (e entender a diferença entre eles), agrupar volumes em volume groups, replicar volumes para outra região ou outro AD e criptografar os volumes.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Mapa do módulo**

| Tema | O que vem |
|---|---|
| Resize | Aumentar o volume e estender a partição dentro do Linux |
| Backups | Cópias de segurança: manuais, por política (agenda), restauração e cópia para outra região |
| Clones | Uma cópia rápida e utilizável de um volume |
| Backup × Clone | Um par confuso clássico |
| Volume groups | Vários volumes tratados como um só (backup e replicação juntos) |
| Replicação | Entre regiões e entre ADs |
| Criptografia | Chaves dos volumes |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O módulo 17 cuidou do backup dos arquivos (no Object Storage). Este cuida do backup dos discos inteiros das VMs. Para o lab, os dois se completam:
- Backup do disco da A1 (boot volume e block volume): recupera a VM inteira se algo der muito errado.
- Backup dos arquivos do GPS no Object Storage: recupera só os dados, e é mais fácil de levar para outro lugar (como uma VM nova em ARM, ou a AWS).

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Backup × clone: vai ser um dos pontos mais cobrados do módulo.
- Replicação entre regiões × entre ADs.
- Volume groups permitem tratar vários volumes de uma vez.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os principais temas do módulo 19?
2. Que par confuso o módulo vai explicar?
3. Qual é a diferença entre o backup dos discos (este módulo) e o backup dos arquivos no Object Storage (módulo 17)?
## Referências
- Documentação oficial da OCI: link da página relacionada
