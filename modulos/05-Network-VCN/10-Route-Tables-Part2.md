# Módulo 05 · Aula 10 — Route Tables Part2

> 📅 Data: 2026-12-20 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A parte 2 traz as regras de funcionamento da route table. Cada subnet tem exatamente uma route table. Quando duas regras servem para o mesmo destino, vence a mais específica. E se nenhuma regra servir, o tráfego é descartado.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Associação subnet ↔ route table

✅ 1 route table → várias subnets      (ex.: a padrão usada por 3 subnets)
❌ 1 subnet     → várias route tables  (impossível)

Cada subnet tem uma, e só uma, route table.

A regra mais específica vence (longest prefix match)

Exemplo da aula, na route table de uma subnet:

Destino	Target
0.0.0.0/0 (toda a internet)	Internet Gateway
Faixa de IPs do Object Storage	Service Gateway

Os IPs do Object Storage também cabem em 0.0.0.0/0, então as duas regras servem. Quem ganha é a mais específica: o tráfego vai pelo Service Gateway.

👉 Mais específica = prefixo maior (o /x maior). O /0 é a regra mais genérica que existe.

Sem regra correspondente → tráfego descartado.

Pegadinha do console: a route table padrão mostra "0 regras", mesmo tendo a rota local implícita.

Exemplo completo: route table da subnet privada (de um banco de dados)

Destino	Target	Para quê
0.0.0.0/0	NAT Gateway	Baixar patches da internet
Serviços da Oracle (Object Storage)	Service Gateway	Acesso privado ao Object Storage

Todos os targets e quando usar cada um

Target	Uso
Internet Gateway	Subnet pública com acesso direto à internet (nos dois sentidos)
NAT Gateway	Subnet privada saindo para a internet, só ida (unidirecional)
Service Gateway	Acesso privado aos serviços da Oracle
LPG (Local Peering Gateway)	Falar com outra VCN na mesma região (peering)
DRG (Dynamic Routing Gateway)	Falar com a rede on-premises
Private IP	Mandar o tráfego para uma instância da VCN (ex.: firewall)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Lembra do backup no Object Storage que está nos planos? Se a route table da sua subnet tiver só 0.0.0.0/0 → Internet Gateway, o backup vai pela internet pública. Adicionando um Service Gateway com uma regra para os serviços da Oracle:

o tráfego passa a ir pelo SGW, porque a mais específica vence;
o backup nunca sai para a internet, e você ganha segurança.

Você aplicaria, no seu próprio lab, exatamente o exemplo da aula. 🎯
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
1 subnet = 1 route table, mas 1 route table = N subnets.
A mais específica vence. Entre 0.0.0.0/0 → IGW e a faixa do Object Storage → SGW, o tráfego para o Object Storage vai pelo SGW.
Sem correspondência = descarte. Não existe "rota padrão automática" para fora da VCN.
O console mostra 0 regras na route table padrão, mas a rota local existe.
NAT = unidirecional: a instância inicia a conexão de dentro para fora, e ninguém de fora inicia uma conexão para dentro.
LPG → mesma região. DRG → on-premises (e também peering entre regiões, que aparece mais adiante).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Uma subnet pode estar associada a duas route tables? E uma route table a duas subnets?
Uma route table tem 0.0.0.0/0 → IGW e 10.1.0.0/16 → DRG. Para onde vai um pacote com destino 10.1.5.20? Por quê?
O que acontece com um pacote que não corresponde a nenhuma regra?
Por que o console mostra "0 regras" na route table padrão?
Qual target você usaria para: (a) falar com outra VCN na mesma região; (b) falar com o data center da empresa; (c) passar todo o tráfego por um firewall?
## Referências
- Documentação oficial da OCI: link da página relacionada