# Módulo 10 · Aula 05 — Zonas DNS públicas

> 📅 Data: 2026-12-28 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
A zona DNS pública resolve nomes na internet e guarda os registros oficiais do seu domínio nos servidores de nomes da OCI. Colocá-la para funcionar tem 3 passos: criar a zona com o mesmo nome do domínio, delegar a zona (trocar os servidores de nomes no registrador, onde o domínio foi comprado) e adicionar os registros.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os 3 passos**

    1. Criar a zona pública na OCI (mesmo nome do domínio) → a OCI gera os registros NS e SOA
    2. Delegar a zona → copiar os NS da OCI para o painel do registrador
    3. Adicionar os registros → A, AAAA, MX, CNAME...

**Passo 1: criar a zona**
- O nome da zona precisa ser igual ao nome do domínio que você comprou (ex.: comprou samvit.site → a zona se chama samvit.site)
- Ao criar, a OCI gera automaticamente os registros NS (a lista dos servidores de nomes dela) e SOA

**Passo 2: delegar a zona**
- Sem a delegação, a zona existe na OCI, mas a internet não sabe que deve perguntar a ela
- Quando você compra um domínio (no exemplo, na GoDaddy, que é um registrador), ele já vem apontando para os servidores de nomes do próprio registrador
- Delegar = no painel de DNS do registrador, substituir esses servidores de nomes pelos que a OCI gerou no passo 1
- A partir daí, quem responde pelo domínio é a OCI

**Passo 3: adicionar os registros**
- Todo registro tem um campo chamado RDATA (record data), que é a informação do registro
- Exemplo: num registro A, o RDATA é o endereço IP
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Este é o passo a passo exato se você comprar um domínio para o GPS. No Brasil, domínios .com.br são registrados no Registro.br, e o painel dele tem a opção de alterar os servidores DNS. É lá que você colaria os NS da OCI.

Dois cuidados práticos:
- A troca de servidores de nomes pode levar algumas horas para se espalhar pela internet (a "propagação"). Não estranhe se não funcionar na hora.
- Confira o custo da zona de DNS da OCI antes de criar, já que o seu orçamento é de US$ 1. Se a ideia for só ter um nome para o GPS, o DuckDNS gratuito resolve sem precisar de zona própria.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Zona pública = resolve nomes na internet, com os registros nos servidores de nomes da OCI.
- O nome da zona deve ser igual ao do domínio.
- NS e SOA são criados automaticamente.
- Delegar = copiar os NS da OCI para o registrador, substituindo os NS originais. Sem isso, a zona não fica acessível pela internet.
- RDATA = os dados do registro (num registro A, o IP).
- A delegação é feita no painel do registrador, e não na OCI.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os 3 passos para colocar uma zona DNS pública para funcionar?
2. Que nome a zona pública precisa ter?
3. O que significa delegar a zona? Onde esse passo é feito?
4. O que acontece se você criar a zona na OCI mas não fizer a delegação?
5. O que é o RDATA de um registro? Dê um exemplo.
## Referências
- Documentação oficial da OCI: link da página relacionada
