# Módulo 19 · Aula 08 — Demo: copiar um backup para outra região

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
A demo copia um backup de boot volume de Phoenix para Ashburn. Na região de destino, a cópia funciona exatamente como o backup original: pode ser restaurada num AD de lá, usada para criar uma instância ou até copiada de novo para uma terceira região. É a base da recuperação de desastres entre regiões para os discos das VMs.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Copiar:** Storage → Block Volume Backups → Boot Volume Backups → backup → Actions → Copy to another region
- Nome: o mesmo + "-from-phoenix" (para saber de onde veio)
- Região de destino: Ashburn
- Criptografia: pode ser mudada na cópia (a demo manteve a padrão)
- Copy boot volume

**2. Conferir no destino:** mudar para Ashburn → Storage → Block Volume Backups → Boot Volume Backups
- O backup aparece como Creating, com as mesmas informações do original (origem, região de origem, tipo, backup size e volume size)
- Quando a cópia termina → Available

**3. O que dá para fazer com a cópia**

| Ação | Detalhe |
|---|---|
| Restaurar | Como qualquer backup: nome (restored-from-phoenix-backup), compartment, AD do destino, tamanho, desempenho, policy |
| Criar uma instância | A partir do volume restaurado |
| Copiar de novo para outra região | Cópia em cadeia: permitida |
| Apagar | Como qualquer backup |

**Cópia manual x automática**

| Forma | Como |
|---|---|
| Manual (esta demo) | Actions → Copy to another region, um backup de cada vez |
| Automática | Backup policy personalizada com o cross-region copy target (19.6) |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Com esta aula, dá para fechar a comparação dos três jeitos de levar dados para outra região, um par confuso clássico:

| Recurso | O que leva | Automático? | Cadeia? |
|---|---|---|---|
| Replicação do Object Storage (17.2) | Objetos novos de um bucket | Sim | Não |
| Cópia de backup de block volume (esta aula) | Um backup do disco | Manual, ou automático pela policy | Sim |
| Replicação de block volume entre regiões (próximas aulas) | O volume, continuamente | Sim | (a ver) |

Para o lab, a cópia manual de um backup para Vinhedo, de vez em quando, é uma boa opção de "seguro" contra problemas na região de São Paulo, sem pagar uma replicação contínua. Confira antes se a sua conta está inscrita em Vinhedo e o custo de armazenamento lá.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Um backup pode ser copiado para outra região: Actions → Copy to another region.
- Na região de destino, a cópia funciona como um backup normal.
- A cópia é restaurada num AD da região de destino.
- Backups de block volume podem ser copiados em cadeia (de uma região para outra, e de lá para uma terceira).
- Para automatizar: backup policy personalizada com cross-region copy.
- Não confunda: na replicação do Object Storage, a cadeia não é permitida (17.2).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Como copiar um backup de block volume para outra região?
2. O que dá para fazer com a cópia na região de destino?
3. Um backup copiado pode ser copiado de novo para uma terceira região?
4. Como automatizar a cópia de backups para outra região?
5. Qual é a diferença entre essa cópia e a replicação do Object Storage em relação à cadeia?
## Referências
- Documentação oficial da OCI: link da página relacionada
