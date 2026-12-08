# Módulo 02 · Aula 3 — Creating Identity Domains

> 📅 Data: 2026-12-05 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Além do default domain, é possivel criar outros dominios adicionais visando separar populações de identidades diferentes, ex: funcionarios, parceiros/fornecedores, clientes e ambientes de teste. Cada dominio é um diretorio independente, com seus usuarios, grupos, configurações de segurança e aplicações.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Conceitos-chave

Por que ter mais de um domínio

Separar tipos de usuários (ex.: funcionários x clientes de um app)
Separar ambientes (ex.: produção x testes), para testar configurações de segurança sem afetar quem está em produção
Atender requisitos de isolamento e conformidade

O que é criado junto com o domínio

Um usuário administrador do domínio (informado na criação)
O grupo Domain Administrators, já com esse usuário dentro

Região

Home region do domínio = a região que estava selecionada no console no momento da criação
Domínios adicionais não são replicados para outras regiões por padrão (diferente do Default, que é replicado para todas as regiões assinadas). A replicação precisa ser configurada.

Domínio x compartment

	Domínio de identidade	                        Compartment

Separa	Quem (identidades: usuários, grupos, apps)	O quê (recursos: VCN,        instâncias, buckets)

Exemplo	Funcionários x clientes	Produção x testes |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
 Dominio é criado junto a sua tenancy e armaneza nele todas as informações basicas, usuarios, politicas de segurança, grupos de usuarios, aplicações. Todo dominio está inserido na região em que sua tenancy está inscrita.

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Sua home region é sa-vinhedo-1: um domínio criado com o console nela terá Vinhedo como home region
No Entra ID, a ideia de separar populações lembra ter tenants diferentes ou usuários convidados (B2B) separados dos internos

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
O tipo do domínio (Free, Premium etc.) define os recursos e limites disponíveis
Home region = região do console na hora da criação, então confira a região antes de criar
Não confundir domínio (identidade) com compartment (recursos)
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Cite dois motivos para criar um domínio adicional.
O que é criado automaticamente junto com um novo domínio?
Como é definida a home region de um domínio?
Domínios adicionais são replicados para outras regiões automaticamente?
Qual é a diferença entre domínio e compartment?
## Referências
- Documentação oficial da OCI: link da página relacionada