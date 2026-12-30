# Módulo 19 · Aula 16 — Demo: replicação entre regiões de Volume Groups

> 📅 Data: 2026-12-30 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A demo cria um volume group com uma backup policy, faz um backup do grupo inteiro e ativa a replicação do grupo para outra região. Ela mostra três vantagens de trabalhar em grupo: um backup do grupo cria backups de todos os volumes com o mesmo timestamp; a replicação e a ativação valem para todos de uma vez; e o grupo protege os seus membros contra exclusão acidental.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar o grupo:** Storage → Volume Groups → Create → demo-volume-group → compartment → AD 1 (todos os volumes do grupo precisam estar no mesmo AD)

**2. Escolher os volumes**
- Campo de cluster placement group: só para quem usa esse recurso (não usado)
- Block volumes e boot volumes → os 4 primeiros

**3. Replicação entre regiões:** pulada na criação
- Dica: se for usar a replicação no grupo, desative antes a replicação individual de cada volume

**4. Backup policy do grupo**
- Aparecem as policies personalizadas → demo-from-scratch (com cópia agendada para outra região)
- Volumes com uma policy diferente da do grupo são listados, com duas opções:

| Opção | O que acontece |
|---|---|
| Remove | O volume sai do grupo (a demo fez isso com o bv-01) |
| Unassign | A policy individual do volume é removida, e ele passa a usar a do grupo (bv-02) |

- Revisar → Create → abas do grupo: volumes, backups, clones e réplicas

**5. Backup do grupo:** Create volume group backup → demo-group-backup → Create
- Em Block volume backups aparecem 3 backups individuais, um por volume, todos com o mesmo timestamp
- O backup pode ser restaurado volume por volume ou o grupo inteiro (Volume group backups → Restore)
- O backup do grupo também pode ser copiado para outra região: todos os backups vão juntos

**6. Replicação do grupo:** grupo → Edit → ativar a cross-region replication → Ashburn, AD 1 → nome: demo-volume-group-from-phoenix → confirmar o custo → criptografia padrão → Update
- Em Ashburn: Storage → Volume Group Replicas → a réplica do grupo, e as réplicas individuais de cada volume
- Ativação: uma réplica por vez, ou a réplica do grupo, que cria todos os volumes de uma vez

**7. Proteção do grupo**
- Tentar apagar um backup que faz parte do backup do grupo → erro
- Tentar apagar um volume do grupo → a opção nem aparece, com um aviso de que ele pertence a um grupo
- Para apagar, é preciso tirar do grupo primeiro
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
A proteção contra exclusão é um benefício "escondido": num grupo, ninguém apaga um disco ou um backup por engano, porque a OCI exige tirá-lo do grupo antes. É uma camada extra de segurança, parecida com o que vimos nas retention rules do Object Storage (17.7), mas para discos.

E o "mesmo timestamp" é o que faz o backup do grupo ser crash consistent (19.14): no lab, o boot volume e o volume de dados da A1 seriam copiados no mesmo instante.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Os volumes do grupo precisam estar no mesmo AD.
- Para replicar o grupo, desative a replicação individual dos volumes.
- Volume com policy diferente: remover do grupo ou desassociar a policy dele.
- Backup do grupo = um backup por volume, todos com o mesmo timestamp.
- Restauração: volume por volume ou o grupo inteiro.
- Replicação do grupo: gera uma réplica do grupo e réplicas individuais.
- Ativar a réplica do grupo cria todos os volumes de uma vez.
- Backups e volumes do grupo não podem ser apagados individualmente sem tirar do grupo.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que exigência a demo destacou sobre o AD dos volumes de um grupo?
2. O que fazer com os volumes que têm uma backup policy diferente da do grupo?
3. O que aparece em Block volume backups depois de um backup do grupo?
4. Como restaurar os volumes de um backup de grupo?
5. O que é criado na região de destino quando a replicação do grupo é ativada?
6. Por que não dá para apagar um volume ou um backup que faz parte de um grupo?
## Referências
- Documentação oficial da OCI: link da página relacionada
