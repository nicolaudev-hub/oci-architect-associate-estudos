# Módulo 17 · Aula 15 — Demo: criar uma Pre-Authenticated Request

> 📅 Data: 2026-12-30 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
A demo cria duas PARs. A primeira dá acesso de leitura a um único objeto. A segunda dá leitura e escrita ao bucket inteiro, com listagem de objetos, e serve até para enviar arquivos com o curl, sem nenhuma credencial. Dois avisos importantes: a URL da PAR aparece uma única vez, e o Content-Type do objeto decide se o navegador mostra o arquivo ou o baixa.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Onde fica:** Bucket → aba Management → Pre-authenticated requests → Create
- (Lembrete: ao tentar tornar um bucket público, a própria OCI sugere usar uma PAR)

**2. PAR de um objeto**
- Nome (o sugerido) → alvo: Object → sample01.jpeg
- Acesso: read, write ou read/write
- Expiração: obrigatória (pode ser daqui a 1 dia ou 10 anos, mas nunca ilimitada)
- Create → ⚠️ a URL aparece só desta vez. Copie na hora. Se perder, é preciso criar outra PAR
- Teste: a URL normal do objeto (View object details) não abre sem login. A URL da PAR abre ✅

**3. Por que o arquivo foi baixado em vez de aberto?**
- O Content-Type do objeto estava como application/octet-stream ("um arquivo binário qualquer"), e os navegadores baixam esse tipo
- Solução: reenviar o objeto informando o tipo certo:

    oci os object put -ns <namespace> -bn <bucket> --file sample01.jpeg --content-type image/jpeg

- Depois disso, o navegador mostra a imagem

**4. PAR do bucket inteiro**
- Alvo: Bucket → acesso: read e write → ativar a listagem de objetos (object listing) → Create → copiar a URL
- Abrir a URL no navegador → aparece a lista de objetos do bucket
- Enviar um arquivo pelo curl, sem credenciais:

    curl --upload-file sample03.png "<URL-da-PAR>"

- O sample03.png aparece no bucket ✅

**Resumo das duas PARs**

| | PAR de objeto | PAR de bucket |
|---|---|---|
| Alvo | sample01.jpeg | Todo o bucket |
| Acesso | Read | Read e write |
| Listagem | Não se aplica | Ativada |
| O que deu para fazer | Abrir ou baixar o arquivo | Listar os objetos e enviar arquivos com o curl |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O Content-Type é um conceito de HTTP que aparece em todo lugar no desenvolvimento web: é o mesmo cabeçalho que o seu servidor do GPS manda para dizer ao navegador se a resposta é HTML, JSON, uma imagem PNG ou um arquivo de tiles. Se o tipo estiver errado, o navegador se comporta de forma estranha (baixa em vez de mostrar, ou não carrega a imagem). Você já viu um problema parecido com as imagens dos marcadores no GPS.

E a PAR de write com o curl mostra o risco: qualquer pessoa com aquela URL consegue gravar no seu bucket até a data de expiração. Por isso, a URL de uma PAR tem que ser tratada como uma senha, e a expiração deve ser curta.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- As PARs ficam na aba Management do bucket.
- A URL só aparece uma vez, na criação.
- Toda PAR tem expiração. Não existe PAR ilimitada.
- PARs não podem ser editadas: mudar a expiração ou perder a URL = criar outra.
- PAR de bucket pode ter a listagem de objetos ativada.
- Com uma PAR de write, dá para enviar arquivos com ferramentas HTTP comuns (curl).
- O Content-Type do objeto define como o navegador o trata.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde se cria uma PAR?
2. Por que é importante copiar a URL da PAR logo na criação?
3. Por que a imagem foi baixada em vez de aparecer no navegador? Como isso foi resolvido?
4. Que opção a PAR do bucket teve que a PAR do objeto não tinha?
5. Como a demo enviou um arquivo para o bucket sem credenciais?
6. Por que a URL de uma PAR deve ser tratada como uma senha?
## Referências
- Documentação oficial da OCI: link da página relacionada
