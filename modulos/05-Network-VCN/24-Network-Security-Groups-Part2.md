# Módulo XX · Aula YY — Network Security Groups

> 📅 Data: 2026-12-20 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
A parte 2 revisa o NSG e acrescenta três regras importantes: tudo precisa estar na mesma VCN, não existe NSG padrão e o stateless tem um caso de uso específico, que são sites com tráfego muito alto.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  1. A mesma VCN é obrigatória

Todos os recursos associados a um NSG precisam estar na mesma VCN que ele.
Para um NSG referenciar outro (por exemplo, source = NSG-WEB), os dois precisam estar na mesma VCN.

2. Não existe NSG padrão

	Criado automaticamente com a VCN?
Route table	✅ Sim
Security list	✅ Sim
DHCP options	✅ Sim
NSG	❌ Não, você precisa criar

3. O exemplo do slide

NSG-A (stateful, ingress, 0.0.0.0/0, TCP 80) → aplicado a 2 instâncias
NSG-B (ingress TCP 22) → aplicado a 1 instância, que fica acessível por SSH a partir da internet
Um NSG pode estar em VMs de subnets diferentes, desde que sejam da mesma VCN.

4. A regra stateless de volta, em detalhe

Ingress stateless liberando a porta 80 → é preciso criar a regra de egress correspondente:

Direção	Destino	Protocolo	Porta de origem	Porta de destino
Egress	0.0.0.0/0	TCP	80	Todas

A resposta sai da porta 80 do servidor e vai para qualquer porta do cliente. Lembre que o cliente usa uma porta aleatória, a porta efêmera.

5. Quando usar stateless? Em sites com alto volume de tráfego vindo da internet (HTTP/HTTPS). Rastrear milhões de conexões (o connection tracking) tem um custo, e o stateless elimina esse custo.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Para o seu GPS, stateful é a escolha certa: o volume de tráfego é pequeno, e é mais simples, sem risco de esquecer a regra de volta.
Lembra que o NSG não vem pronto? Para usar o NSG-WEB na A1, você vai precisar criar o NSG, adicionar as regras e associá-lo à VNIC da A1.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Não existe NSG padrão. Se a questão perguntar o que a VCN cria automaticamente, a resposta é route table, security list e DHCP options, mas não NSG.
NSG e os recursos associados precisam estar na mesma VCN. Um NSG não pode referenciar um NSG de outra VCN.
Um NSG pode ser aplicado a VMs de subnets diferentes da mesma VCN. Essa é uma vantagem sobre a Security List, que fica presa a uma subnet.
Stateless = sem connection tracking → recomendado para alto volume HTTP/HTTPS.
Na regra de volta stateless, a porta de origem é 80 (a do servidor), não a de destino.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quais componentes a VCN cria automaticamente? O NSG está entre eles?
Um NSG pode referenciar um NSG de outra VCN?
Num ingress stateless na porta 80, qual é a regra de egress necessária? Qual é a porta de origem dela?
Quando vale a pena usar regras stateless?
Um mesmo NSG pode ser aplicado a VMs em subnets diferentes?
## Referências
- Documentação oficial da OCI: link da página relacionada