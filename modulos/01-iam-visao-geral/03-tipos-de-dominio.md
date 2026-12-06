# Módulo 01 · Aula 03 — Tipos de dominio OCI-IAM

> 📅 Data: 2026-12-06 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Todo domínio de identidade tem um tipo, e o tipo define quais recursos estão disponíveis e quais são os limites (de usuários, aplicações, etc.). Toda conta da OCI nasce com um domínio Default, do tipo Free, que dá conta do básico. Se a necessidade crescer, dá para mudar o tipo para um mais completo.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Tipo | Para quem | O que lembrar |
|---|---|---|
| Free |  |  |  Quem só precisa gerenciar o acesso aos recursos da OCI	É o tipo do domínio Default, criado junto com a conta. Limite de 2.000 usuários, então não serve para a força de trabalho de uma empresa grande
| Oracle Apps |  |  |Clientes de serviços Oracle (SaaS, PaaS, GBU, VBCS)	Vem junto com a compra desses serviços. Não dá para criar pelo console
| Oracle Apps Premium |  |  |  Premium	Empresas com aplicações Oracle (E-Business Suite, PeopleSoft, banco de dados), locais ou na OCI	Cenários híbridos (proxies, gateways, bridges). Aceita apps de fora da Oracle, mas no máximo 6
| Premium |  |  |  AM corporativo completo	Todos os recursos, sem restrições, e limites altos. Para quem quer a Oracle como provedor de identidade principal da empresa, inclusive em cenários híbridos
| External User |  |  |Não funcionários: terceirizados e consumidores	Login social, autocadastro (self-service), gerenciamento de senha pelo próprio usuário, escala para muitos usuários |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
Funcionários da empresa         →  Premium (ou Free, se for só acesso à OCI)
Parceiros, terceirizados        →  External User
Clientes / app pública          →  External User
Ecossistema de apps da Oracle   →  Oracle Apps Premium
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
⚠️ Pontos de atenção
Oracle Apps ≠ Oracle Apps Premium. O primeiro vem junto com serviços Oracle e não pode ser criado pelo cliente. O segundo pode ser escolhido no console.
Os limites mudam com o tempo. O próprio instrutor pede para consultar a documentação oficial. Para a prova, foque na lógica (Free é limitado, Premium é completo, External User é para quem não é funcionário), mais do que em decorar números.
Dá para mudar o tipo de um domínio, por exemplo de Free para Premium ou External User, quando a necessidade crescer.

🔗 Conexão com o seu lab
O seu domínio Default é do tipo Free, e ele é mais do que suficiente para o seu laboratório: um usuário administrador, alguns grupos e as políticas que vamos criar para o Terraform.
⚠️ Cuidado prático: os tipos além do Free são pagos. Como a sua conta está em PAYG, mudar o tipo do domínio "só para testar" pode gerar cobrança no cartão. Se quiser explorar, explore olhando as opções, sem confirmar a mudança. E, se algo escapar, o alerta de orçamento de US$ 1 avisa.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
❓ Perguntas de revisão
Toda conta nova da OCI já vem com um domínio. Qual é o nome dele e de que tipo ele é?
Uma empresa quer dar acesso aos terceirizados e liberar o autocadastro de clientes num app público. Qual tipo de domínio faz mais sentido?
Qual é a diferença entre Oracle Apps e Oracle Apps Premium?
Por que o tipo Free não é indicado para gerenciar o acesso de todos os funcionários de uma empresa grande?
## Referências
- Documentação oficial da OCI: link da página relacionada