# Módulo 02 · Aula 4 — Managing groups

> 📅 Data: 2026-12-05 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
 Um grupo é omposto por um conjunto de usuarios que exercem as mesmas responsabilidades e por isso necessitam dos mesmos previlegios.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  Para que servem os grupos

Benefício	Exemplo
Organizar por função	Um grupo NetworkAdmins para quem gerencia a rede, outro para quem cuida das instâncias, outro para certificados
Simplificar permissões	A permissão é dada uma vez ao grupo, e não a cada usuário
Auditoria e conformidade	Fica fácil ver quais grupos acessam cada recurso e identificar riscos |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
  O fluxo de trabalho

1. O administrador do domínio cria os grupos (ex.: Engenharia, Marketing, Financeiro)
        ↓
2. Adiciona os usuários aos grupos, conforme a função de cada um
        ↓
3. Escreve políticas definindo o que cada grupo pode fazer

3. Os 2 grupos que todo domínio já traz

Grupo	Características
Domain Administrators	Recebe o usuário admin criado junto com o domínio. Não pode ser excluído e precisa de no mínimo 1 usuário. Quem estiver nele tem controle total sobre o domínio
All Domain Users	Todo usuário novo entra nele automaticamente. Não aparece na aba Groups e não pode ser excluído
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
No Entra ID é igual: grupos de segurança recebem as permissões, e o grupo "todos os usuários" tem o mesmo risco.
No lab (Terraform): criar um grupo TerraformLab, colocar nele o usuário do Terraform e dar só as permissões de rede e computação. Nada de usar o administrador.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Pontos de atenção (cara de prova)
All Domain Users é invisível na aba Groups, mas existe. Pegadinha clássica.
Cuidado ao dar acesso a uma aplicação para o All Domain Users: como todos os usuários estão nele, todo mundo ganha acesso.
Domain Administrators segue a lógica do grupo Administrators da tenancy (aula 2.2): não pode ser excluído, precisa de pelo menos 1 membro, e quem entra ganha poder total (aqui, sobre o domínio).
Um usuário pode estar em vários grupos. As permissões se somam.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Por que é melhor dar permissões a um grupo do que a cada usuário?
Um usuário novo não foi adicionado a nenhum grupo. Ele faz parte de algum grupo mesmo assim? Qual?
Por que você não encontra o All Domain Users na aba Groups? Qual é o risco de dar acesso a uma aplicação para ele?
O que acontece com um usuário adicionado ao Domain Administrators?
Para o seu lab, que grupos você criaria? Pelo menos dois, com a função de cada um.
## Referências
- Documentação oficial da OCI: link da página relacionada