# Módulo 05 · Aula 26 — Security Lists

> 📅 Data: 2026-12-20 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
A Security List também é um conjunto de regras de firewall (ingress e egress), mas associado à subnet: vale para todas as instâncias dentro dela. Quando uma VNIC tem security lists e NSGs ao mesmo tempo, a OCI aplica a união de todas as regras. O tráfego passa se qualquer uma delas tiver uma regra Allow.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Associada à subnet, aplicada na VNIC

A security list é associada à subnet, mas a OCI aplica as regras em cada VNIC dentro dela.
Uma mesma security list pode ser associada a várias subnets: no exemplo da aula, a mesma lista protegia as subnets A, B e C.
Uma subnet pode ter até 5 security lists (aula 5.22).

Caso de uso típico: regras que toda a VCN precisa seguir. Você coloca essas regras numa security list e a associa a todas as subnets.

A regra da união

VNIC ← Security List 1 + Security List 2 (da subnet)
     ← NSG-A + NSG-B                     (da VNIC)
         ↓
Regras efetivas = UNIÃO de todas
Pacote passa  ⇔  existe pelo menos UMA regra Allow em qualquer uma delas

Isso confirma o que você viu na demo 5.25: a security list não tinha a porta 80, o NSG tinha, e o tráfego passou.

⚖️ Security List × NSG: a tabela para a prova
	Security List	NSG
Associada a	Subnet	VNIC (e LB, API Gateway…)
Alcance	Todas as VMs da subnet	Só as VNICs escolhidas
Criada automaticamente?	✅ Sim (a padrão)	❌ Não
Limite	5 por subnet	5 por VNIC
Source/destination type	CIDR, Service	CIDR, Service, NSG
Pode referenciar a si mesmo?	❌ Não	✅ Sim (outro NSG)
Stateful/stateless	Ambos	Ambos  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
A regra da união tem uma consequência importante para a segurança do seu lab. Imagine que você crie o NSG-WEB com regras bem restritas para a A1. Se a security list padrão da subnet continuar com SSH aberto para 0.0.0.0/0, a A1 continua com a porta 22 exposta. A regra mais permissiva vence, porque basta uma regra Allow.

Por isso, a limpeza da security list padrão (remover o SSH aberto, já que você usa o Tailscale) é o primeiro passo antes de qualquer NSG. Um NSG bem configurado não compensa uma security list aberta demais. 🛡️
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Security List → subnet, mas aplicada na VNIC. Essa frase pode aparecer na prova.
União: se qualquer security list ou NSG permitir, o tráfego passa.
As regras são só de permissão (Allow). O tráfego passa só se existir uma regra Allow. Sem regra, o tráfego é bloqueado.
Security List NÃO aceita outra security list como origem. Só CIDR ou Service. Essa é a diferença técnica em relação ao NSG.
Uma security list pode servir várias subnets.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
A security list é associada a quê? Em que nível ela é aplicada?
Uma VNIC está numa subnet com uma security list que bloqueia a porta 443, mas um NSG dela libera a 443. O tráfego passa? Por quê?
Quais tipos de origem a security list aceita? Qual tipo o NSG aceita a mais?
Por que um NSG restrito não protege uma VM se a security list da subnet estiver aberta demais?
Quando faz mais sentido usar security list em vez de NSG?
## Referências
- Documentação oficial da OCI: link da página relacionada