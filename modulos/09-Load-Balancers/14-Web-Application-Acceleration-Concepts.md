# Módulo 09 · Aula 14 — Web Application Acceleration: conceitos

> 📅 Data: 2026-12-24 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A aula detalha as regras do Web Application Acceleration. O cache guarda as respostas dos backends no próprio Load Balancer, mas só de requisições GET e HEAD com resposta HTTP 200, até 100 MB e por 10 minutos por padrão. A compressão usa só gzip. E há uma regra de segurança importante: não se deve colocar páginas dinâmicas em cache.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Cache**
- O LB guarda parte das respostas dos backends, e as requisições seguintes saem do próprio LB
- Benefícios: menos carga nos backends e menos latência

**Compressão**
- As respostas dos backends são comprimidas antes de chegar ao usuário
- Benefícios: menos banda usada e resposta mais rápida pela rede
- Algoritmo suportado: só gzip

**Acceleration:** é a peça que liga uma política de WAA a um Load Balancer. Ao associar uma acceleration à política, o LB passa a aplicar o cache e/ou a compressão definidos nela.

**Cache purge (limpeza do cache)**
- Apaga o conteúdo do cache: as próximas requisições voltam a ser atendidas pelos backends
- É irreversível: o cache apagado não pode ser restaurado
- Serve para quando o conteúdo do backend mudou e o cache ficou desatualizado

**As regras do cache**

| Regra | Valor |
|---|---|
| Camada | Só Load Balancer de camada 7 |
| O que entra no cache e na compressão | Só respostas HTTP 200 a requisições GET e HEAD |
| Tamanho máximo do cache | 100 MB |
| Ao atingir 100 MB | Remove os itens menos acessados e mantém os mais usados |
| Tempo padrão no cache | 10 minutos (configurável) |
| Respostas com o cabeçalho Set-Cookie | Não entram no cache |

**Quanto tempo guardar no cache**

| Conteúdo | Tempo de cache |
|---|---|
| Estático | Pode ser longo |
| Que muda com frequência | Deve ser curto |

**Conteúdo desatualizado:** o conteúdo em cache continua sendo servido até expirar ou até um purge manual, mesmo que o arquivo já tenha sido apagado do backend.

**⚠️ Segurança: não colocar páginas dinâmicas em cache**
Páginas dinâmicas podem conter segredos (por exemplo, parâmetros de estado do OAuth, usados no login), mesmo quando estão atrás de autenticação. Se forem para o cache, podem ser entregues a outro usuário e vazar informação.

**O efeito nas métricas**

| Métrica | Efeito | Causa |
|---|---|---|
| Bytes recebidos pelo cliente | ↓ | Compressão |
| Bytes enviados pelo LB | ↓ | Compressão |
| Bytes enviados pelo backend | ↓↓ (queda drástica) | Cache: a maioria das requisições nem chega ao backend |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Pensando no GPS:
- Tiles do mapa → conteúdo estático, perfeito para cache com tempo longo
- Respostas da API de rotas → dinâmicas e diferentes para cada pedido, então não devem ir para o cache
- A página de login de qualquer projeto futuro → nunca em cache, pela regra de segurança desta aula

Essa separação (o que é estático e o que é dinâmico) é a primeira pergunta a fazer antes de configurar qualquer cache, seja no WAA, no Caddy ou numa CDN.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- WAA só para Load Balancer de camada 7.
- Compressão = só gzip.
- Cache e compressão só para HTTP 200 em GET e HEAD.
- Cache máximo de 100 MB. Quando enche, saem os itens menos acessados.
- Tempo padrão no cache: 10 minutos.
- Set-Cookie na resposta → não vai para o cache.
- Cache purge é irreversível.
- Não coloque páginas dinâmicas em cache (risco de vazar segredos).
- O cache pode servir conteúdo desatualizado até expirar ou ser limpo.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que algoritmo de compressão o WAA suporta?
2. Que tipo de requisição e de resposta pode ir para o cache?
3. Qual é o tamanho máximo do cache, e o que acontece quando ele enche?
4. Qual é o tempo padrão de cache? Como ele deve ser ajustado para conteúdo estático e para conteúdo que muda com frequência?
5. Por que a Oracle recomenda não colocar páginas dinâmicas em cache?
## Referências
- Documentação oficial da OCI: link da página relacionada
