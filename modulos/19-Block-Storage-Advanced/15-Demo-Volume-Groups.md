# Módulo 19 · Aula 15 — Demo: Volume Groups

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A demo cria um volume group com cinco volumes do mesmo AD (três block volumes e dois boot volumes). Na criação, dá para ativar a replicação entre regiões e escolher uma backup policy para o grupo. Ao tentar criar um segundo grupo, os volumes do primeiro não aparecem para seleção, o que confirma, na prática, a regra de que cada volume pertence a um único grupo.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Ambiente:** blockvolume-1, 2 e 3 + dois boot volumes, todos no AD 1

**1. Criar o grupo:** Block Storage → Volume Groups → Create volume group
- Nome: oci-architect-associate-volume-group-demo → compartment → availability domain: AD 1 → Next

**2. Escolher os volumes:** compartment à esquerda, volumes à direita
- Os três block volumes + os dois boot volumes → 5 volumes → Next

**3. Opções do grupo**
- Replicação entre regiões do grupo inteiro (não ativada na demo) → Next
- Backup policy para o grupo → Next
- Revisar → Create

**4. Conferir:** página do grupo → os block volumes listados → Resources → Boot volumes → os dois boot volumes

**5. Testar a regra de um grupo por volume:** Create volume group → secondvg → AD → Next
- Os volumes do primeiro grupo não aparecem para seleção ✅

**6. Ações do grupo:** menu (...) → Create volume group backup ou Create volume group clone

**Etapas da criação**

| Etapa | O que se define |
|---|---|
| 1 | Nome, compartment e AD |
| 2 | Os volumes (block e boot) |
| 3 | Replicação entre regiões (opcional) |
| 4 | Backup policy (opcional) |
| 5 | Revisão |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Para o desenho que comentei na aula anterior (A1 com boot volume + volume de dados), o volume group traz uma vantagem prática: você aplica uma única backup policy ao grupo, em vez de configurar cada volume separadamente. Isso simplifica a configuração e garante que os dois discos sejam sempre copiados juntos.

Uma observação para o lab: os backups do grupo contam no limite de backups gratuitos como backups de cada volume. Então, um grupo com 2 volumes e 4 backups semanais pode ocupar o dobro do espaço da cota. Confira antes de montar.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O volume group é criado num AD, e os volumes precisam estar nesse AD.
- Pode ter block volumes e boot volumes juntos.
- Na criação: replicação entre regiões e backup policy, opcionais, valendo para o grupo inteiro.
- Um volume que já está num grupo não aparece para outro grupo.
- Ações do grupo: backup e clone do grupo inteiro.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Os volumes de um volume group podem estar em ADs diferentes?
2. Quais opções podem ser definidas para o grupo na criação?
3. Por que os volumes do primeiro grupo não apareceram na criação do segundo?
4. Que operações dá para fazer com o grupo inteiro?
5. Por que aplicar uma backup policy ao grupo em vez de a cada volume?
## Referências
- Documentação oficial da OCI: link da página relacionada
