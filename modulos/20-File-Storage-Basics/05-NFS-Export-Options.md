# Módulo 20 · Aula 05 — NFS Export Options

> 📅 Data: 2026-12-30 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
As NFS export options controlam o acesso a um file system por IP ou bloco CIDR do cliente: quem pode montar, com leitura ou leitura e escrita, de portas privilegiadas ou não, e se os usuários do cliente são "rebaixados" para um usuário anônimo (squash). Duas regras decidem tudo: a primeira opção que bate com o IP do cliente é aplicada e as outras são ignoradas, e, para bloquear um cliente, basta que o IP dele não esteja em nenhum export.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Exemplo do slide**

| Cliente | Subnet | File System A | File System B |
|---|---|---|---|
| Client X | 10.0.0.0/24 | Leitura e escrita | Sem acesso |
| Client Y | 10.0.1.0/24 | Sem acesso | Só leitura |

- Export options do FS A: source 10.0.0.0/24, read-write
- Export options do FS B: source = IP do Client Y, read-only
- ⚠️ Para negar completamente o acesso: o IP ou o CIDR do cliente não pode estar em nenhum export de nenhum mount target ligado ao file system. Não existe uma regra de "negar"

**A primeira regra que bate vence**

| Ordem | Source | Acesso |
|---|---|---|
| 1ª | 10.0.0.0/16 | Read-only |
| 2ª | 10.0.0.8 | Read-write |

- Um cliente com IP 10.0.0.8 recebe read-only, porque o IP já está no /16 da primeira regra, e a segunda é ignorada
- Lição: coloque as regras mais específicas primeiro

**As 4 opções**

| Opção | Valores | Significado |
|---|---|---|
| Source | IP ou CIDR | Quem é o cliente NFS |
| Ports | Privileged ou Any | Privileged = só portas que o root pode abrir (mais seguro) |
| Access | Read-only ou Read-write | O que o cliente pode fazer |
| Squash | All, Root ou None | Se os IDs de usuário (UID) e de grupo (GID) do cliente são trocados por um usuário anônimo |

**Squash**

| Valor | Quem é remapeado para anônimo |
|---|---|
| All | Todos os usuários e grupos |
| Root | Só o root (UID/GID 0) |
| None | Ninguém |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
- As export options controlam o acesso por IP ou CIDR do cliente.
- A primeira opção que bate com o IP do cliente é aplicada. As outras são ignoradas.
- Para negar o acesso, não inclua o IP do cliente em nenhum export.
- Opções: source, ports (privileged/any), access (read-only/read-write) e squash (all/root/none).
- Só o root pode abrir portas privilegiadas.
- Squash root = só o root vira anônimo. Squash all = todos viram anônimos. None = ninguém.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- As export options controlam o acesso por IP ou CIDR do cliente.
- A primeira opção que bate com o IP do cliente é aplicada. As outras são ignoradas.
- Para negar o acesso, não inclua o IP do cliente em nenhum export.
- Opções: source, ports (privileged/any), access (read-only/read-write) e squash (all/root/none).
- Só o root pode abrir portas privilegiadas.
- Squash root = só o root vira anônimo. Squash all = todos viram anônimos. None = ninguém.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Para que servem as NFS export options?
2. Como negar o acesso de um cliente a um file system?
3. Com as regras "10.0.0.0/16 read-only" e depois "10.0.0.8 read-write", que acesso tem o cliente 10.0.0.8? Por quê?
4. Quais são as quatro opções de uma export option?
5. O que significa exigir portas privilegiadas?
6. Qual é a diferença entre os valores all, root e none do squash?
## Referências
- Documentação oficial da OCI: link da página relacionada
