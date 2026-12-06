# Módulo 01 · Aula 2 — Dominios de Identidade

> 📅 Data: 2026-12-06 · ⏱️ Duração: 09 min

## Resumo em 3 linhas
Um dominio de identidade é um serviço do IAM completo e independente dentro da OCI, cada dominio possui seus usuarios, seus grupos e politicas, suas configurações de login,
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
| Um dominio de identidade armazena Usuarios, grupos dinamicos, papeis, aplicações integradas, configurações de federação, autenticação MFA e segurança adaptativa|
| Como todo recurso OCI habita dentro de um compartimento, com o dominio não é diferente. Ainda é possivel escolher e definir quem administra cada dominio.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Casos de Uso tendo um unico dominio por publico

Funcionarios (WorkForce) --> equipe interna (Publico) --> acesso a apps da nuvem e locais

Parceiros (B2B) --> Fornecedores e distribuidores (Publico) --> Sistema de pedidos e cadeia de suprimentos

Clientes (B2C) --> Consumidores --> Apps publicas e com cadastro proprio

4 capacidades centrais do OCI IAM com domínios

| # | Capacidade | Pergunta que responde |
|---|---|---|
| 1 | Autenticação de entrada e SSO (*inbound*) | Como os usuários entram no IAM? (login social, federação, AD, MFA) |
| 2 | Repositório e ciclo de vida de identidades | Como os usuários são criados, sincronizados e removidos? |
| 3 | Autenticação de saída e SSO (*outbound*) | Como o IAM leva o usuário para outras aplicações (SaaS, Linux, VPN)? |
| 4 | Autorização com políticas | O que cada um pode fazer nos recursos da OCI? |

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Entrada vs. Saida é a parte que mais confunde. Uma analogia:
Inbound é a portaria do prédio: onde você prova quem é para entrar no IAM.
Outbound é o crachá que, depois de entrar, te da acesso as portas das outras salas (as aplicações), sem precisar se identificar de novo.
AD Bridge ≠ Provisioning Bridge: o primeiro é específico para o Active Directory da Microsoft; o segundo, para outros diretórios.
Autenticação delegada significa que o AD continua sendo a "fonte da verdade" das senhas. Ela não é copiada para a OCI.
Domínio ≠ compartimento, mas um está dentro do outro: o domínio guarda identidades e, como recurso, fica dentro de um compartimento.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
❓ Perguntas de revisão
Por que uma empresa criaria domínios separados para funcionários e para clientes, em vez de colocar todos no mesmo?
Qual é a diferença entre autenticação de entrada e de saída? Dê um exemplo de cada.
Na autenticação delegada com o AD Bridge, onde a senha do usuário é verificada?
Uma aplicação antiga não suporta SAML nem OAuth. Ela ainda pode usar o SSO do domínio? Como?
Se o domínio de identidade também é um recurso, o que isso permite fazer com ele em termos de compartimentos e políticas?
## Referências
- Documentação oficial da OCI: link da página relacionada