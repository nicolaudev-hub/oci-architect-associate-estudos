# Módulo 19 · Aula 07 — Demo: restaurar um backup de Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Restaurar um backup sempre cria um volume novo: o volume original não é alterado. Como os backups são regionais e os volumes pertencem a um AD, na restauração você escolhe o AD (o que permite "mover" um volume entre ADs) e pode aumentar o tamanho. Um boot volume restaurado pode ser anexado a outra instância como disco secundário (para troubleshooting) ou usado para criar uma instância nova.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Encontrar o backup:** Storage → Block Volume Backups
- Os backups de boot volume não aparecem na primeira lista: Volume Backups → Boot Volumes

**2. Restaurar:** backup → Actions → Restore boot volume
- Nome: restore-demo → compartment → availability domain (AD 1)
- ⚠️ Os backups são regionais, mas o volume restaurado pertence a um AD, então é preciso escolher o AD
- Tamanho: Default (o tamanho original) ou Custom, para aumentar (a demo foi para 100 GB)
- Desempenho: VPUs, performance-based auto-tune e detached volume auto-tune
- Backup policy: escolher uma ou deixar sem
- Replicação cross-AD ou cross-region: opcional
- Restore boot volume → provisioning → Available

**3. Usar o volume restaurado**

| Uso | Como |
|---|---|
| Disco secundário de outra instância (troubleshooting, recuperar arquivos) | Attached instances → Attach |
| Criar uma instância nova | Actions → Create instance, ou escolher o boot volume na tela de criação de instância |

**Usos da restauração**
- Recuperar dados depois de um problema
- Mover um volume de um AD para outro (backup no AD 1 → restaurar no AD 2)
- Criar um volume maior (é uma das opções de resize offline da aula 19.2)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Fazer backup sem nunca testar a restauração é uma das falhas mais comuns em empresas: o backup existe, mas, no dia do problema, descobre-se que ele não funciona. Por isso, um bom plano de backup inclui testes periódicos de restauração.

No lab, o teste seria: restaurar o backup do boot volume da A1 como um volume novo, anexá-lo a outra VM como disco secundário, montar e conferir se os arquivos do GPS estão lá. Depois, apagar o volume restaurado, para não ocupar a cota gratuita.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A restauração cria um volume novo. O original não muda.
- Backups são regionais. Volumes são de um AD. Na restauração, escolhe-se o AD.
- Restaurar em outro AD = mover o volume entre ADs.
- Dá para restaurar num tamanho maior, mas nunca menor.
- Os backups de boot volume ficam numa lista separada.
- Um boot volume restaurado pode virar disco secundário ou criar uma instância nova.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que acontece com o volume original quando você restaura um backup?
2. Por que é preciso escolher um AD na restauração?
3. Como usar um backup para mover um volume de um AD para outro?
4. Dá para restaurar um backup num volume maior? E menor?
5. Onde ficam os backups de boot volume no console?
6. Quais são os dois usos de um boot volume restaurado mostrados na demo?
## Referências
- Documentação oficial da OCI: link da página relacionada
