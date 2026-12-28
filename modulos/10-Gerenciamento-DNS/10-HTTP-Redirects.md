# Módulo 10 · Aula 10 — HTTP redirects

> 📅 Data: 2026-12-28 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
O serviço de DNS da OCI também faz redirecionamento HTTP: ele manda quem acessa um domínio ou subdomínio para outra URL. Os casos de uso vão de juntar dois domínios da mesma empresa num só até avisar os buscadores que um domínio foi aposentado. Para o redirecionamento funcionar, é preciso criar também o registro DNS correspondente (um CNAME) na zona.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os 4 cenários de HTTP redirect**

| Cenário | Exemplo |
|---|---|
| Redirecionar todo o tráfego HTTP de uma zona para outra (mapeamento um para um) | test.net → test.com |
| Redirecionar um subdomínio específico para uma URL HTTP | promo.test.net → http://test.com/promocao |
| Redirecionar um subdomínio para uma URL com porta | example.test.net → http://sample.test.net:8080 |
| Redirecionar um domínio permanentemente | Um domínio aposentado, com o código 301 |

**Os campos de configuração**
- Zona + domínio/subdomínio de origem
- Destino: protocolo, host, porta e, opcionalmente, caminho (path) e query
- Código de resposta:

| Código | Significado |
|---|---|
| 301 | Movido permanentemente (moved permanently) |
| 302 | Redirecionamento temporário |

**Por que usar o 301 num domínio aposentado:** ele avisa os buscadores e os navegadores que o endereço mudou de vez, e eles atualizam as informações (por exemplo, os buscadores passam a indexar o endereço novo).

**O passo que não pode faltar:** depois de criar o redirecionamento, é preciso adicionar um registro CNAME na zona DNS. A própria tela de criação tem uma opção para criar esse registro.
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O caso do 301 aparece muito em migrações: se um dia o GPS mudar de domínio (por exemplo, do DuckDNS para um domínio próprio), um redirecionamento 301 do endereço antigo para o novo garante que quem tiver o link antigo continue chegando ao site.

E a diferença 301 × 302 vale para qualquer servidor web, não só para a OCI: o Caddy e o NGINX também fazem redirecionamentos com esses mesmos códigos.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- HTTP redirect faz parte do serviço de DNS da OCI.
- Zona inteira → outra zona é um mapeamento um para um.
- Dá para redirecionar um subdomínio para uma URL, inclusive com porta.
- 301 = permanente (informa os buscadores). 302 = temporário.
- O redirecionamento só funciona com o registro CNAME na zona.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Cite os 4 cenários de HTTP redirect do DNS da OCI.
2. Qual é a diferença entre os códigos 301 e 302?
3. Por que usar o 301 num domínio que foi aposentado?
4. Que registro DNS precisa ser criado para o redirecionamento funcionar?
## Referências
- Documentação oficial da OCI: link da página relacionada
