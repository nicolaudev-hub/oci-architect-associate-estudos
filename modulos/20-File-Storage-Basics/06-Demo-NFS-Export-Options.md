# Módulo 20 · Aula 06 — Demo: NFS Export Options

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
A demo cria duas regras de export para o mesmo file system: leitura e escrita para um único IP (a instância 1) e só leitura para todo o resto (0.0.0.0/0). A instância 2 consegue montar, mas não consegue gravar, o que prova que a ordem das regras importa. Depois, testa o squash: com "all", todos os arquivos criados viram do usuário nobody (UID 65534). Com "root", só o que o root cria vira nobody.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Onde fica:** File system → Exports → export path → NFS client export options → Edit options

**Os campos de uma export option**

| Campo | Valores | Na demo |
|---|---|---|
| Source | IP ou CIDR | 1ª regra: IP da instância 1 com /32. 2ª regra: 0.0.0.0/0 |
| Ports | Privileged ou Any | Any |
| Access | Read-write (padrão) ou Read-only | 1ª: read-write. 2ª: read-only |
| Anonymous access | Allowed ou não | Se o LDAP ou o Kerberos falhar, permite usar a autenticação sys com o UID e o GID do squash |
| Authentication | SYS (permissões UNIX, o padrão), KRB5 (Kerberos), KRB5I (Kerberos + integridade dos dados), KRB5P (Kerberos + integridade + criptografia em trânsito) | SYS |
| Squash | None, Root ou All | None (no começo) |
| Squash UID / GID | Para quem o usuário é remapeado | 65534 = nobody |

**1. Testar a ordem das regras**

| Instância | Regra que bate | Resultado |
|---|---|---|
| Instância 1 (IP com /32) | A 1ª | Grava normalmente ✅ |
| Instância 2 (qualquer outro IP) | A 2ª (0.0.0.0/0) | Monta, mas não consegue salvar o arquivo ❌ |

- Se a regra 0.0.0.0/0 fosse a primeira, até a instância 1 ficaria só com leitura

**2. Testar o squash** (na instância 1, num diretório com permissão total)

| Squash | Arquivo criado por | Dono do arquivo |
|---|---|---|
| None | opc | opc |
| All | opc | nobody (UID e GID 65534) |
| Root | root (sudo) | nobody |
| Root | opc | opc |

- Para ver os números: ls -ln (mostra o UID e o GID em vez dos nomes)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Os UIDs no NFS são uma pegadinha comum entre servidores Linux: o NFS não envia o nome do usuário, envia o número (UID). Se o usuário "nicolau" tem UID 1001 numa VM e 1002 em outra, os arquivos criados por um aparecem como de "outra pessoa" no outro. Por isso, em ambientes com NFS compartilhado, os UIDs precisam ser iguais em todas as máquinas, ou centralizados num LDAP (por isso o LDAP aparece nas opções).

E as opções do Kerberos (KRB5P) resolvem a autenticação e a criptografia do NFS em ambientes corporativos. É o que um Active Directory faz no mundo Windows, um tema que você já conhece pelo Entra ID.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- As export options ficam no export path, e um export pode ter várias regras, avaliadas em ordem.
- Regra mais específica (/32) antes da genérica (0.0.0.0/0).
- Access: read-write é o padrão.
- Authentication: SYS (padrão), KRB5, KRB5I, KRB5P (este último com criptografia em trânsito).
- Squash all = todos viram anônimos. Squash root = só o root vira anônimo.
- 65534 = nobody (o UID e o GID padrão do squash).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que a instância 2 conseguiu montar o file system, mas não conseguiu salvar o arquivo?
2. O que aconteceria se a regra 0.0.0.0/0 viesse antes da regra /32?
3. Quais são as opções de autenticação, e qual delas inclui criptografia em trânsito?
4. Com o squash "all", de quem fica um arquivo criado pelo opc?
5. Com o squash "root", de quem fica um arquivo criado com sudo? E um criado pelo opc?
6. Que número de UID e GID a demo usou para o squash, e a que usuário ele corresponde?
## Referências
- Documentação oficial da OCI: link da página relacionada
