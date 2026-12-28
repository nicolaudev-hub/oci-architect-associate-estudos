# Módulo 10 · Aula 11 — Traffic Management

> 📅 Data: 2026-12-28 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
O Traffic Management é a parte "inteligente" do DNS da OCI. Em vez de devolver sempre a mesma resposta (o mesmo IP), ele escolhe a resposta para cada consulta seguindo regras definidas por você: de onde vem o usuário, se o servidor está saudável, como dividir a carga. Assim, o mesmo domínio pode levar usuários diferentes a servidores diferentes.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**

    Usuário ──consulta abc.com──► servidor recursivo ──► OCI DNS + Traffic Management
                                                          (aplica as regras)
                                                           ├──► endpoint 1
                                                           ├──► endpoint 2
                                                           └──► endpoint 3

**Exemplos de condições**
- A localização geográfica do usuário
- A saúde dos endpoints
- Dividir a carga entre os endpoints, ou manter um principal e usar outro só se ele cair (failover)

**Os componentes**

| Componente | O que é |
|---|---|
| Steering policy | O conjunto de regras (a lógica) que define como as respostas são escolhidas. É o "framework" de traffic management para as zonas públicas |
| Attachment | A ligação de uma steering policy a uma zona DNS pública |
| Rule | O critério que a policy usa para filtrar as respostas, conforme as propriedades da consulta (geolocalização, saúde do endpoint...) |
| Answers (answer pool) | Os registros que podem ser devolvidos como resposta, ou seja, os endpoints possíveis |

**⚠️ O detalhe do attachment:** com uma steering policy ligada à zona, a resposta passa a ser montada pela policy, e não pelos registros da zona. Os registros da zona continuam lá, mas são ignorados para os nomes cobertos pela policy.

**Os tipos de steering policy (aprofundados na próxima aula)**
- Failover
- Load balancer
- Geolocation
- ASN
- IP prefix  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Existe uma diferença importante entre balancear pelo DNS e balancear com um Load Balancer (módulo 9):
- O Load Balancer decide a cada requisição, e percebe na hora se um backend caiu.
- O DNS só decide quando o nome é consultado. Depois disso, a resposta fica guardada em cache pelo tempo do TTL (o time to live do registro), no navegador e nos servidores recursivos.

Ou seja, se um servidor cair, os usuários que já guardaram aquele IP em cache continuam tentando o servidor que caiu até o TTL expirar. Por isso, policies de DNS como o failover costumam usar TTLs baixos. Na prática, as duas coisas se combinam: o DNS escolhe a região ou o datacenter, e o Load Balancer distribui dentro dele.


## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Traffic Management = respostas DNS inteligentes, conforme regras.
- Steering policy = a lógica. Rules = os critérios. Answers = os registros possíveis. Attachment = a ligação com a zona pública.
- Com o attachment, a resposta vem da steering policy, e não dos registros da zona.
- 5 tipos de policy: failover, load balancer, geolocation, ASN e IP prefix.
- O traffic management atua sobre zonas DNS públicas.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que o Traffic Management faz de diferente de uma zona DNS comum?
2. Cite duas condições que podem influenciar a resposta.
3. Qual é a diferença entre steering policy, rule e answer pool?
4. O que muda na resposta de um nome quando a zona tem uma steering policy ligada?
5. Por que o failover pelo DNS é menos imediato do que o de um Load Balancer?
## Referências
- Documentação oficial da OCI: link da página relacionada
