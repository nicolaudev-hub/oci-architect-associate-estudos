# Módulo 17 · Aula 14 — Pre-Authenticated Requests

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Uma pre-authenticated request (PAR) gera uma URL única que dá acesso a um bucket, a um objeto ou a um prefixo, sem que a pessoa precise de credenciais próprias da OCI. Ela é a alternativa segura a um bucket público. Toda PAR tem uma data de expiração obrigatória, não pode ser editada e depende das permissões de quem a criou: se o criador perder o acesso, a PAR para de funcionar.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Gera uma URL única. Quem tiver a URL acessa o recurso usando ferramentas HTTP comuns (navegador, curl, wget)
- Exemplo: dar a um parceiro de negócios acesso aos relatórios financeiros trimestrais, sem chaves de API

**Regras**

| Regra | Detalhe |
|---|---|
| Expiração | Obrigatória, mas sem limite: pode ser tão longe no futuro quanto você quiser |
| Edição | Não dá para editar. Para mudar o acesso ou ativar a listagem de objetos, crie uma nova PAR |
| Permissões do criador | Se o criador for apagado ou perder as permissões, a PAR para de funcionar |
| Exclusão | Uma PAR não permite apagar buckets nem objetos |

**Tipos de acesso**
- Read (leitura)
- Write (escrita)
- Read e write (leitura e escrita)

**Alvo**

| Alvo | Alcance |
|---|---|
| Bucket | Todos os objetos do bucket |
| Objeto | Um objeto específico |
| Prefixo | Todos os objetos do bucket com um prefixo |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Uma PAR é, na prática, uma senha em forma de link: quem tiver a URL tem o acesso. Por isso:
- Nunca coloque uma URL de PAR no repositório público, num print ou num chat.
- Use expirações curtas (horas ou dias, não anos), mesmo que não haja limite.
- Uma PAR só de write num prefixo é um jeito interessante de receber arquivos de alguém (como um "upload anônimo") sem dar acesso de leitura ao resto do bucket.

E o detalhe das "permissões do criador" importa em empresas: se a PAR foi criada por um funcionário que saiu e teve a conta desativada, todos os links dele param de funcionar de uma vez. Por isso, PARs de longo prazo costumam ser criadas por contas de serviço, e não por pessoas.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- PAR = acesso sem credenciais próprias, por uma URL única.
- É a alternativa recomendada a um bucket público.
- A data de expiração é obrigatória, sem limite máximo.
- PARs não podem ser editadas: para mudar, crie outra.
- Dependem das permissões do criador.
- Acessos: read, write ou read/write.
- Alvos: bucket, objeto ou prefixo.
- Não permitem apagar buckets nem objetos.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é uma pre-authenticated request, e por que ela é melhor que um bucket público?
2. A data de expiração é obrigatória? Existe um limite máximo?
3. Dá para editar uma PAR? Como mudar o acesso?
4. O que acontece com uma PAR se o usuário que a criou perder as permissões?
5. Quais tipos de acesso e quais alvos uma PAR pode ter?
6. Uma PAR permite apagar objetos?
## Referências
- Documentação oficial da OCI: link da página relacionada
