# Módulo 09 · Aula 05 — Load Balancer Policies

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
A aula aprofunda as 3 políticas de balanceamento (round robin, least connections e IP hash) e acrescenta duas coisas: dá para dar peso (weight) a cada backend, e a política é aplicada de um jeito diferente conforme o tipo de tráfego (TCP, HTTP com sticky session ou HTTP sem sticky session). A aula também mostra quando cada política faz sentido.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **As 3 políticas e quando usar**

| Política | Como distribui | Quando usar |
|---|---|---|
| Round robin (padrão) | Em sequência: um servidor de cada vez | Quando os backends têm capacidade parecida e as requisições exigem uma carga parecida |
| Least connections | Para o backend com menos conexões ativas | Para equilibrar o número de conexões ativas, por exemplo quando as requisições têm durações muito diferentes |
| IP hash | O IP de origem vira a chave do hash: o mesmo IP vai sempre para o mesmo backend | Quando o cliente precisa cair no mesmo servidor sem usar cookie (vale para tráfego não-sticky) |

**Quando o round robin NÃO é uma boa escolha**
- Backends com capacidades diferentes: o servidor mais fraco recebe a mesma quantidade de requisições que o mais forte
- Requisições com cargas muito diferentes: uma leva 50 s e outra 10 s, e a fila desequilibra

**Peso (weight):** dá para atribuir um peso a cada backend server, para mandar mais tráfego aos servidores mais potentes (ex.: least connections ponderado).

**A política muda conforme o tipo de tráfego**

| Tipo de tráfego | Como a política é aplicada |
|---|---|
| TCP | A política e o peso decidem só a primeira requisição. Os pacotes seguintes daquela conexão vão para o mesmo backend |
| HTTP sticky | O backend é definido pela informação de sessão do cookie |
| HTTP não-sticky | A política e o peso são aplicados a cada requisição. A requisição 1 pode ir para o backend 1 e a requisição 2, para o backend 2 |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Um cuidado com o IP hash no mundo real: muitos clientes podem chegar com o mesmo IP. Uma empresa inteira atrás de um NAT, por exemplo, aparece como um único IP público, igual ao NAT Gateway da OCI (aula 5.14). Nesse caso, todos os usuários daquela empresa vão para o mesmo backend, e um servidor pode ficar sobrecarregado. Por isso, quando o objetivo é manter a sessão do usuário, o cookie (sticky session) costuma ser uma escolha mais precisa do que o IP hash.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Round robin é o padrão, e funciona melhor com backends de capacidade parecida e requisições de carga parecida.
- Least connections = o backend com menos conexões ativas.
- IP hash = o mesmo IP de origem vai sempre para o mesmo backend, no tráfego não-sticky.
- Dá para dar peso aos backends.
- TCP: a política só vale para a primeira requisição da conexão.
- HTTP sticky: quem decide é o cookie.
- HTTP não-sticky: a política vale para cada requisição.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Em que situação o round robin não é uma boa escolha?
2. Para que serve o peso (weight) nos backends?
3. Num Load Balancer TCP, a política de balanceamento é aplicada a cada pacote? Explique.
4. Qual é a diferença de comportamento entre HTTP sticky e HTTP não-sticky?
5. Por que o IP hash pode sobrecarregar um único backend quando muitos usuários estão atrás de um NAT?
## Referências
- Documentação oficial da OCI: link da página relacionada
