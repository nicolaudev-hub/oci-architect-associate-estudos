# Módulo 05 · Aula 9 — Route Tables

> 📅 Data: 2026-12-20 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A route table decide para onde vai o tráfego que sai das subnets. Ela é uma lista de regras do tipo "se o destino for X, mande para Y". Toda route table tem também uma rota local invisível, que permite a comunicação entre todas as subnets da VCN sem você configurar nada.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Dois tipos de route table

Tipo	Como surge	Para quê
Padrão	Criada automaticamente com a VCN	As subnets usam por padrão
Personalizada	Você cria	Dar roteamento diferente a cada subnet (pública × privada)

A rota local implícita

Toda route table, padrão ou personalizada, tem uma rota local que não aparece no console.
É ela que deixa as subnets da mesma VCN conversarem entre si sem nenhuma regra extra.
Por isso a route table "vazia" da aula 5.7 não estava vazia de verdade: ela tinha a rota local, só que invisível.

Estrutura de uma regra: duas colunas

Destination CIDR	Target (next hop, próximo salto)
0.0.0.0/0	Internet Gateway
Destination CIDR = para onde o tráfego quer ir. 0.0.0.0/0 significa "qualquer IP", ou seja, a internet.
Target = por onde o tráfego deve passar, o próximo salto.

Targets possíveis numa regra

Internet Gateway
NAT Gateway
Service Gateway
DRG (Dynamic Routing Gateway)
LPG (Local Peering Gateway)
Private IP (o IP privado de uma instância, como um firewall)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Na VM, rode:

bash
ip route

Vai aparecer algo como:

default via 10.0.0.1 dev enp0s6
10.0.0.0/24 dev enp0s6 proto kernel scope link
default via 10.0.0.1 = a rota padrão da VM aponta para o gateway da subnet, o 2º IP reservado.
A partir daí, quem decide se o tráfego vai para o Internet Gateway é a route table da VCN, com a regra 0.0.0.0/0 → IGW.

São duas tabelas de rota, uma dentro da VM (Linux) e outra na VCN (OCI), trabalhando juntas. Saber explicar isso numa entrevista mostra que você entende o caminho completo de um pacote. 🎯
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
A rota local é implícita: ela existe mas não aparece na lista. Se a prova perguntar como as subnets da mesma VCN se comunicam sem regra nenhuma, a resposta é a rota local.
0.0.0.0/0 = toda a internet, a "rota padrão".
Target = próximo salto, não o destino final.
Route tables personalizadas existem porque a subnet pública e a privada precisam de caminhos diferentes: a pública sai pelo IGW e a privada pelo NAT. Foi exatamente isso que o wizard montou na aula 5.8.
A rota local não libera o tráfego sozinha. A route table diz o caminho, mas quem permite ou bloqueia é a security list ou o NSG. São duas camadas diferentes.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a diferença entre route table padrão e personalizada? Por que criar uma personalizada?
O que é a rota local, e por que ela não aparece no console?
Numa regra de rota, o que significam "destination CIDR" e "target"?
Escreva a regra que manda o tráfego de uma subnet privada para a internet.
Cite quatro tipos de target possíveis.
## Referências
- Documentação oficial da OCI: link da página relacionada