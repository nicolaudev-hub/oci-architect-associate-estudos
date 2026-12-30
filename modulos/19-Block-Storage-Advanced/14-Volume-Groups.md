# Módulo 19 · Aula 14 — Volume Groups

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Um volume group junta vários volumes (boot volumes e block volumes) para que eles sejam tratados como uma coisa só. O principal benefício: backups e clones de todos os volumes do grupo no mesmo instante, com consistência de falha (crash consistent). Isso é essencial para aplicações que espalham dados por vários discos. O recurso é gratuito.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que é**
- Um grupo de volumes: boot volumes (o disco do sistema) e block volumes (os discos de dados)
- Permite backups e clones point-in-time e crash consistent de todo o grupo
- Crash consistent: todos os volumes são "fotografados" no mesmo instante, como se a máquina tivesse desligado de repente. Ao restaurar, os discos estão em sincronia entre si

**Limites e regras**

| Regra | Detalhe |
|---|---|
| Volumes por grupo | Até 32 |
| Tamanho total | Até 128 TB, somando todos os volumes (podem ter tamanhos diferentes) |
| Grupos por volume | Cada volume pode estar em um único grupo |
| Apagar o grupo | Só o grupo é apagado. Os volumes continuam existindo |
| Apagar um volume do grupo | É preciso tirá-lo do grupo antes |
| Custo | Nenhum custo extra |

**Caso de uso: aplicação em várias camadas**

    Camada web       → volume A
    Camada de app    → volume B
    Banco de dados   → volume C
            ↓
    Volume group (A + B + C) → um backup consistente de tudo, no mesmo instante

- Backups automáticos do grupo, por agenda, com uma backup policy
- Restauração do grupo inteiro de uma vez
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Imagine a A1 do GPS com dois discos: o boot volume (sistema e Docker) e um block volume de dados (banco e tiles). Se você fizer backups separados, um pode ser tirado às 3h00 e o outro às 3h05. Se o banco gravar algo nesse intervalo, ao restaurar os dois, eles não "batem" um com o outro. Com um volume group, os dois são fotografados no mesmo instante, e a restauração volta a um estado coerente.

E como ele é gratuito, é uma boa prática colocar todos os discos de uma mesma aplicação num grupo, mesmo num lab.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Volume group = boot volumes + block volumes juntos.
- Backups e clones point-in-time e crash consistent.
- Até 32 volumes, até 128 TB no total.
- Cada volume pertence a um único grupo.
- Apagar o grupo não apaga os volumes.
- Para apagar um volume, tire-o do grupo antes.
- Aceita backup policies (backups agendados) e restauração do grupo inteiro.
- Sem custo extra.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é um volume group, e que tipos de volume ele pode conter?
2. O que significa um backup ser crash consistent?
3. Quantos volumes cabem num grupo, e qual é o tamanho máximo total?
4. Um volume pode estar em mais de um grupo?
5. O que acontece com os volumes quando você apaga o volume group?
6. Por que um volume group é útil para uma aplicação com web, app e banco em discos diferentes?
## Referências
- Documentação oficial da OCI: link da página relacionada
