# Módulo 15 · Aula 06 — Demo: upload, acesso ao objeto e visibilidade do bucket

> 📅 Data: 2026-12-30 · ⏱️ Duração: 13 min

## Resumo em 3 linhas
A demo envia objetos para buckets pelo console (com prefixos que simulam pastas) e pela OCI CLI, e mostra o efeito da visibilidade do bucket. Todo bucket nasce privado: a URL de um objeto só funciona com autenticação. Ao tornar o bucket público, qualquer pessoa com a URL acessa os objetos, mas a própria OCI avisa que isso não é recomendado e sugere usar pre-authenticated requests (PARs).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Upload pelo console** (ideal para arquivos menores que 2 GB e em pouca quantidade)
- Bucket → Upload objects (no topo ou na aba Objects)
- Object name prefix: level1/level2/ → ⚠️ termine com /, senão o texto vira parte do nome de cada arquivo em vez de uma "pasta"
- Storage tier do objeto: Standard, Infrequent Access ou Archive (escolhido por objeto, no upload)
- Additional checksum: o MD5 já é criado automaticamente e guardado nos metadados. Este campo adiciona outros tipos de checksum
- Selecionar ou arrastar um ou vários arquivos → (opcional) response headers e metadados → Next → resumo → Upload objects

**Os 3 tiers (lembrete)**

| Tier | Para quê | Custo |
|---|---|---|
| Standard | Acesso frequente e imediato | Armazenamento mais caro |
| Infrequent Access | Acesso raro | Armazenamento mais barato, mas paga pelo acesso (pelo dado lido) |
| Archive | Raramente usado: backups, auditoria. Acesso não imediato | O mais barato, para grandes volumes |

**2. Acessar o objeto**
- Objeto → View object details → URL
- Bucket privado (o padrão) → abrir a URL sem estar logado → erro: bucket não existe ou sem autorização

**3. Visibilidade do bucket:** Actions → Edit visibility → Public
- Opção extra: permitir que os usuários listem os objetos do bucket
- Aviso da OCI: público não é o recomendado. Prefira pre-authenticated requests
- Depois disso, a URL funciona sem login ✅
- Abrindo a raiz do bucket, a lista mostra o nome completo: level1/level2/sample01.jpeg, o que prova que as "pastas" são só prefixos no nome

**4. Upload pela OCI CLI** (melhor para muitos arquivos ou arquivos grandes)

    oci -i
    oci os object put -ns <namespace> -bn demo-aa-ocicli --file sample01.jpeg --name demo01.jpeg

- --name renomeia o objeto no bucket
- A saída mostra o MD5 e o ETag do objeto
- Como o bucket demo-aa-ocicli é privado, a URL do objeto não funciona sem autenticação
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Bucket público é uma das causas mais comuns de vazamento de dados em nuvem (na AWS, os "S3 buckets abertos" já expuseram milhões de registros). Para o seu lab, a regra é simples: o bucket de backup fica sempre privado. Se um dia precisar compartilhar um arquivo, use uma PAR com prazo de validade.

E o MD5 serve para você também: depois de baixar um backup, compare o hash com o do objeto (md5sum arquivo no Linux) para garantir que ele não chegou corrompido.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Todo bucket é criado como privado por padrão.
- Bucket público = acesso sem autenticação. Pode também permitir a listagem dos objetos.
- O recomendado para compartilhar objetos são as pre-authenticated requests, não um bucket público.
- O tier pode ser escolhido por objeto no upload: Standard, Infrequent Access ou Archive.
- Infrequent Access: armazenamento mais barato, mas cobra pelo acesso.
- O MD5 é gerado automaticamente no upload e guardado nos metadados.
- Prefixo: termine com /.
- Console: arquivos menores que 2 GB e poucos arquivos. CLI: muitos arquivos ou arquivos grandes.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a visibilidade padrão de um bucket?
2. O que acontece ao abrir a URL de um objeto de um bucket privado sem estar autenticado?
3. Qual é a alternativa recomendada a um bucket público para compartilhar objetos?
4. Por que o prefixo precisa terminar com /?
5. Qual é a diferença de custo entre os tiers Standard e Infrequent Access?
6. Quando usar a CLI em vez do console para fazer upload?
## Referências
- Documentação oficial da OCI: link da página relacionada
