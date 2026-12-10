# Módulo 02 · Aula 6 — Understanding administrator roles

> 📅 Data: 2026-12-05 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
O domain admin pode tudo, mas não deveria fazer tudo sozinho nem dar poder total a quem ajuda. As administrator roles são papéis pré-definidos para delegar parte da administração sem escrever policies.
## Conceitos-chave
## Conceitos-chave

### As roles pré-definidas

| Role | O que faz |
|---|---|
| Identity Domain Administrator | Superusuário: tudo do domínio e delega roles |
| Security Administrator | Políticas de senha, de sign-in, MFA, identity providers |
| Application Administrator | Gerencia aplicações e o acesso de usuários e grupos a elas |
| User Administrator | Usuários, grupos e membros dos grupos (criar, excluir...) |
| User Manager | Mais limitado: todos os usuários ou só de grupos específicos; atualizar, ativar, desativar, resetar senha |
| Help Desk Administrator | Desbloquear conta, resetar senha, fatores de autenticação, bypass codes |
| Audit Administrator | Relatórios e acompanhamento de atividades |

### Admin roles x policies

| | Admin roles | Policies |
|---|---|---|
| Valem para | O domínio (usuários, grupos, apps, segurança) | Recursos nos compartments |
| Como | Atribui um papel pronto | Escreve `Allow group X to ...` |
| Exemplo | Resetar senhas | Criar VMs |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
 Na pratica elas são as boas praticas que os admins do dominio e da tenancy devem seguir para manter uma boa organização de funções e permissões, mantendo tamebm um nivel alto de segurança.
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Entra ID: Global Admin ≈ Identity Domain Administrator; User, Helpdesk, Security e Application Administrator existem lá quase com os mesmos nomes.
Smart NX: apoiar primeiro acesso e resetar senha = Help Desk Administrator, não admin global.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Admin roles não chegam aos compartments. Para recursos, só policy.
User Administrator x User Manager: o Administrator também gerencia grupos; o Manager é limitado e pode ficar restrito a grupos específicos.
Palavras-chave: MFA / password policy / IdP → Security; unlock / bypass code → Help Desk; reports → Audit; app access → Application.
Quem delega roles é o Identity Domain Administrator.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Vantagem de usar admin roles em vez de colocar no Domain Administrators?
Colega precisa configurar MFA e política de senha: qual role?
Diferença entre User Administrator e User Manager?
User Administrator consegue criar uma instância num compartment? Por quê?
Quem pode atribuir admin roles?
## Referências
- Documentação oficial da OCI: link da página relacionada