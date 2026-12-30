# Módulo 15 · Aula 14 — Demo: mudar o tier (lifecycle management)

> 📅 Data: 2026-12-30 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
A demo cria uma lifecycle rule no console e mostra que as opções mudam conforme o bucket. Com versionamento ativo, aparecem as versões como alvo. Com auto-tiering ativo, a ação de mover para o Infrequent Access some. Ela também provoca de propósito o erro mais comum: o serviço Object Storage não tem permissão. A solução é criar uma policy para o serviço, que a própria mensagem de erro mostra.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Onde fica:** Bucket → aba Policies → Lifecycle policy rules → Create rule

**2. Os alvos (targets) dependem do bucket**

| Bucket | Alvos disponíveis |
|---|---|
| Sem versionamento | Objects e uncommitted multipart uploads |
| Com versionamento (demo-aa-version) | Objects, previous versions e uncommitted multipart uploads |

**3. As ações também dependem do bucket**

| Bucket | Ações disponíveis |
|---|---|
| Sem auto-tiering | Move to Archive, Move to Infrequent Access, Delete |
| Com auto-tiering (demo-aa-console) | Move to Archive e Delete. O Infrequent Access fica com o auto-tiering |

**4. Dias:** Move to Archive com 30 dias → objetos não modificados nos últimos 30 dias (ou com mais de 30 dias) vão para o Archive

**5. O erro proposital:** Create rule → "the service does not have sufficient permissions"
- A mensagem de erro mostra a policy necessária
- Identity & Security → Policies → compartment → Create policy → nome: object-storage-policies → editor manual → colar a policy. Na forma, algo como:

    Allow service objectstorage-<região> to manage object-family in compartment <compartment>

- O seu usuário já tinha permissão. Quem faltava era o serviço, que é quem executa a regra
- Create rule de novo → funciona. A regra já nasce ativa (Enabled)

**6. Filtros (Advanced options)**

| Filtro | Exemplo da demo |
|---|---|
| Include prefix | level-01 (ou level-01 e level-02) |
| Include pattern | level-01/level-02/*.jpeg: só os JPEG, sem os PNG |
| Exclude pattern | level-01/*.png: deixar os PNG de fora |

- Sem filtros, a regra vale para todos os objetos do bucket  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare no método de troubleshooting que a demo ensinou: ler a mensagem de erro até o fim. Muitos erros de permissão da OCI já dizem qual é a policy que falta. É um hábito que vale para qualquer ferramenta de DevOps (Terraform, Docker, Kubernetes): o erro costuma dizer o que está errado, se você ler com calma.

E, com esta aula, você tem todas as peças do backup do lab:

| Peça | Aula |
|---|---|
| Bucket privado com prefixos | 15.3 e 15.6 |
| Acesso pela VM sem internet: service gateway | 15.2 |
| Autenticação sem chave: dynamic group + policy (instance principal) | 14.12 e 15.5 |
| Upload pela CLI (e multipart para arquivos grandes) | 15.6 e 15.8 |
| Regras de retenção e limpeza: lifecycle + policy de serviço | 15.13 e 15.14 |

Quando você terminar o curso e fizer as demos, isso pode virar um projeto de portfólio: "backup automatizado de VMs da OCI para o Object Storage, sem chaves estáticas e sem tráfego pela internet".

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- As lifecycle rules ficam na aba Policies do bucket.
- Com versionamento, as versões anteriores aparecem como alvo.
- Com auto-tiering, a ação de mover para o Infrequent Access não aparece.
- As lifecycle rules exigem uma policy para o serviço Object Storage da região (o mesmo tipo do auto-tiering).
- A regra fica ativa logo na criação.
- Filtros: include prefix, include pattern e exclude pattern.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde se criam as lifecycle rules de um bucket?
2. Por que o bucket com versionamento mostrava um alvo a mais?
3. Por que a ação de mover para o Infrequent Access não aparecia num dos buckets?
4. Que erro apareceu na criação da regra, e como ele foi resolvido?
5. Se o usuário já tinha permissão, por que foi preciso criar uma policy?
6. Como fazer uma regra valer só para os JPEG de um prefixo, sem os PNG?
## Referências
- Documentação oficial da OCI: link da página relacionada
