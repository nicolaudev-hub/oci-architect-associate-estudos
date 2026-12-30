# Módulo 19 · Aula 02 — Redimensionar um volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
Um block volume só pode crescer, nunca diminuir. O jeito recomendado é o online resizing: aumentar o volume sem desanexá-lo da instância, sem afetar a aplicação. Mas aumentar no console é só metade do trabalho: dentro do Linux, é preciso fazer o rescan do disco (se ele estiver anexado) e estender a partição. Também existem três caminhos offline.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| 
**Regras gerais**
- ⚠️ Só dá para aumentar. Nunca diminuir (ex.: de 1.024 GB dá para ir até 32 TB, mas não para 512 GB)
- Depois do resize, o primeiro backup do volume é um backup completo (full)
- Com replicação entre regiões ativa: desative antes do resize e reative depois

**Online resizing (o recomendado)**
- Aumenta o volume sem desanexar da instância
- Evita impacto na aplicação
- Depois: rodar os comandos de rescan (para o SO enxergar o tamanho novo) e estender a partição

**As 3 opções offline**

| Opção | Como | O que fazer depois |
|---|---|---|
| Expandir um volume desanexado | Desanexar → aumentar → anexar de novo | Só estender a partição (não precisa de rescan) |
| Restaurar um backup num volume maior | Na restauração, escolher um tamanho maior | Estender a partição |
| Clonar num volume maior | O clone pode ter um tamanho maior que o original | Estender a partição |

**O que fazer no Linux depois do resize**

| Situação | Rescan do disco? | Estender a partição? |
|---|---|---|
| Online (volume anexado) | Sim | Sim |
| Offline (desanexado e anexado de novo) | Não | Sim |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Isso é um clássico do estágio: o servidor "ficou sem espaço". Na nuvem, aumentar o disco leva segundos, mas o Linux não percebe sozinho. Os passos dentro da VM costumam ser:

    lsblk                         # o disco ainda mostra o tamanho antigo
    # comandos de rescan (no console, a OCI mostra os comandos certos para o volume)
    sudo growpart /dev/sdb 1      # estende a partição 1
    sudo resize2fs /dev/sdb1      # estende o sistema de arquivos ext4
    # ou, para xfs: sudo xfs_growfs /mnt/dados
    df -h                         # confere o espaço novo

O ponto que confunde muita gente: são três camadas para crescer (o volume, a partição e o sistema de arquivos), e cada uma precisa de um comando. A demo seguinte deve mostrar isso na prática.

E "só aumentar" tem uma consequência de custo: não dá para devolver espaço depois. No lab, aumente aos poucos, só quando precisar.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Só aumentar, nunca diminuir.
- Online resizing = sem desanexar. É o recomendado.
- Online: rescan + estender a partição. Offline: só estender a partição.
- O primeiro backup depois do resize é full.
- Replicação entre regiões ativa → desativar antes do resize.
- Três caminhos offline: volume desanexado, restaurar backup maior, clonar maior.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Dá para diminuir o tamanho de um block volume?
2. O que é o online resizing, e por que ele é o recomendado?
3. O que é preciso fazer dentro do Linux depois de um online resizing? E depois de um offline?
4. O que precisa ser feito com a replicação entre regiões antes de um resize?
5. Como fica o primeiro backup depois de um resize?
6. Quais são as três opções offline para aumentar um volume?
## Referências
- Documentação oficial da OCI: link da página relacionada
