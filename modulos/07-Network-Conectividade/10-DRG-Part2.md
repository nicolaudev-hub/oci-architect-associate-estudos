# Módulo 07 · Aula 10 — Dynamic Routing Gateway - Parte 2

> 📅 Data: 2026-12-22 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
O DRG decide o próximo salto de cada pacote pela DRG route table associada ao attachment por onde o pacote entrou. Essas tabelas podem ter rotas estáticas (criadas à mão) ou dinâmicas (importadas automaticamente pelas import route distributions). A aula também separa bem os dois mundos: a route table do DRG cuida do pacote que entra no DRG, e a route table da VCN cuida do pacote que entra na VCN.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Política de roteamento = DRG route tables + DRG route distributions**
Juntas, elas definem o que acontece com o tráfego que entra no DRG por cada attachment.

**Dois tipos de rota numa DRG route table**

| Tipo | Como entra na tabela |
|---|---|
| Estática | Você cria manualmente |
| Dinâmica | É importada automaticamente pelas import route distributions (aula 7.9) |

**Cada attachment tem uma DRG route table associada**
- Ela decide o próximo salto do pacote que entrou no DRG por aquele attachment.
- Exemplo: o pacote chega da VCN pelo VCN attachment → a route table associada ao VCN attachment decide para onde ele vai (RPC, VPN, FastConnect...).

**Formas de associar route tables aos attachments**
- Padrão: 2 route tables (uma para os attachments de VCN e outra para todos os outros tipos)
- Uma route table dedicada para cada attachment
- A mesma route table compartilhada por vários attachments

**Route table do DRG × route table da VCN**

    Pacote saindo da VCN → [route table da VCN/subnet] → DRG → [DRG route table do attachment] → próximo salto
    Pacote chegando do DRG → [route table da VCN] → decide o destino dentro da VCN

| | Route table da VCN | DRG route table |
|---|---|---|
| Cuida do pacote que... | Entra na VCN (ou sai da subnet) | Entra no DRG |
| Fica | Na VCN | No DRG, associada a um attachment |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Uma forma simples de lembrar: cada "porta" do DRG (cada attachment) tem um porteiro próprio, e é ele quem diz para onde vai quem acabou de entrar por aquela porta. O porteiro é a DRG route table associada ao attachment.

É o mesmo raciocínio da route table da subnet no módulo 5, só que agora existe uma segunda camada: o pacote sai da subnet seguindo a route table da VCN, chega no DRG e passa a seguir a DRG route table. Em troubleshooting, você confere as duas.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O próximo salto de um pacote dentro do DRG é decidido pela route table associada ao attachment por onde ele ENTROU.
- Rota estática = manual. Rota dinâmica = importada pela import route distribution.
- Cada attachment tem a sua DRG route table, que pode ser dedicada ou compartilhada.
- Padrão: 2 route tables (VCN × todos os outros).
- Não confunda: DRG route table → pacote entrando no DRG. VCN route table → pacote entrando na VCN.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que define o próximo salto de um pacote que entrou no DRG?
2. Qual é a diferença entre rota estática e dinâmica numa DRG route table?
3. Uma mesma DRG route table pode ser usada por vários attachments? E dá para ter uma por attachment?
4. Qual é a diferença entre a route table da VCN e a DRG route table?
5. Quantas DRG route tables existem por padrão, e para quais attachments?
## Referências
- Documentação oficial da OCI: link da página relacionada
