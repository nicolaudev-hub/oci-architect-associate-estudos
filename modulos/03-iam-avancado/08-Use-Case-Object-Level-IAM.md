# Módulo 03 · Aula 8 — Use-Case: Object-Level-IAM

> 📅 Data: 2026-12-18 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
Até agora, o controle de acesso no Object Storage ia até o bucket. Com a variável target.object.name, dá para descer mais um nível e dar permissões diferentes para objetos ou pastas específicas dentro do mesmo bucket. Isso é essencial em data lakes, big data e IoT, onde um bucket pode ter milhões de objetos e várias equipes diferentes.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Revisão: buckets e objetos

Bucket = contêiner que organiza dados não estruturados.
Objeto = cada item guardado (arquivo, imagem, vídeo).
As policies podem ser escritas para buckets, para objects ou para o tipo agregado object-family, que cobre os dois.

A escada de granularidade

tenancy → compartment → bucket → objeto
                        (condição    (condição
                         target.      target.
                         bucket.name) object.name)

O problema que a aula resolve: um único bucket compartilhado com vários datasets. O grupo 1 precisa ler e gravar no dataset 1, enquanto o grupo 2 só pode ler e copiar o mesmo dataset. Com permissão só por bucket, isso não é possível.

Os 4 exemplos da aula (a sintaxe é ilustrativa, montada a partir do que a aula descreve):

1. Acesso total a uma pasta

Allow group Prod-Team to manage objects in compartment X
  where all {target.bucket.name='test-bucket',
             target.object.name=/prod/*/}

O padrão prod/* restringe o acesso aos objetos que começam com prod/, ou seja, à "pasta" prod.

2. Somente leitura na mesma pasta

... where all {target.bucket.name='test-bucket',
               target.object.name=/prod/*/,
               any {request.permission='OBJECT_INSPECT',
                    request.permission='OBJECT_READ'}}

3. "Write-once" na pasta dev: permitir só OBJECT_CREATE e OBJECT_READ. O usuário cria e lê, mas não sobrescreve, não apaga e nem lista a pasta, porque não recebeu OBJECT_INSPECT.

4. Policy direcionada a um usuário específico

Allow any-user to manage objects in compartment X
  where all {request.user.id='<OCID do usuário>',
             target.bucket.name='test-bucket',
             target.object.name=/*.pdf/}

Só aquele usuário, identificado pelo OCID, pode listar, ler, gravar, apagar ou copiar os PDFs daquele bucket.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Está planejado backup das VMs no Object Storage usando dynamic group. Com o que você aprendeu aqui, dá para fazer cada VM gravar só no próprio prefixo: backups/e2-prod/*, backups/e2-mon/*, backups/a1/*. E com o modelo "write-once" (create sem overwrite e sem delete), um servidor comprometido não consegue apagar nem sobrescrever os backups. Isso é proteção contra ransomware e um ótimo exemplo de Blue Team para entrevista. 🛡️
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
target.object.name é a variável do controle em nível de objeto. Não confunda com target.bucket.name, que controla em nível de bucket.
"Pastas" no Object Storage não existem de verdade. São só prefixos no nome do objeto (prod/relatorio.csv). Por isso o controle por pasta é feito com padrão: prod/*.
Padrões usam * entre barras: /prod/*/ e /*.pdf/. É a mesma lógica de pattern das policies condicionais (aula 3.2).
Para ser somente leitura, combine OBJECT_INSPECT e OBJECT_READ dentro de any, que funciona como OU. Os três conjuntos de condições ficam dentro de all, que funciona como E.
Sem OBJECT_INSPECT = sem listar. O usuário pode ler um objeto se souber o nome dele, mas não consegue ver o que existe na pasta.
Isso vale para cenários com milhões de objetos: uma policy com padrão substitui milhares de permissões individuais.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a diferença entre target.bucket.name e target.object.name?
Por que, no Object Storage, uma "pasta" é na verdade um prefixo? Como isso influencia o jeito de escrever a policy?
Na policy de somente leitura, por que as permissões ficam dentro de any e não de all?
Um usuário tem só OBJECT_CREATE e OBJECT_READ na pasta dev/. Ele consegue listar os objetos da pasta? Consegue apagar um arquivo que ele mesmo criou?
Como você usaria object-level IAM para proteger os backups do seu lab contra um servidor invadido?
## Referências
- Documentação oficial da OCI: link da página relacionada