# Módulo 05 · Aula 3 — Virtual Cloud Network

> 📅 Data: 2026-12-18 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
A VCN é a rede privada virtual que você cria dentro de uma região da OCI. É a base de toda a rede: subnets, instâncias, gateways e regras de segurança vivem dentro dela. A analogia do instrutor é a de um auditório isolado dentro da empresa: um espaço separado do barulho, onde só entra quem você deixa.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  Construto regional

REGIÃO (ex.: São Paulo)
┌─────────────────── VCN ───────────────────┐
│   AD1            AD2            AD3        │
└────────────────────────────────────────────┘
        ✅ Pode abranger vários ADs
        ❌ NUNCA abrange duas regiões
A VCN fica sempre em uma única região.
Numa região com 3 ADs, ela abrange os três.

Blocos CIDR da VCN

Pelo menos 1 bloco CIDR é obrigatório.
Até 5 blocos IPv4 e até 5 prefixos IPv6.
Os blocos não podem se sobrepor entre si.
Dá para alterar os blocos depois de criar a VCN.
Tamanho permitido: de /16 até /30.

IPs reservados em toda subnet (exemplo: 192.168.0.0/24)

Posição	IP	Para que serve
1º	192.168.0.0	Endereço da rede
2º	192.168.0.1	Gateway padrão da subnet
Último	192.168.0.255	Broadcast

Nenhum deles pode ser dado a uma instância. Uma /24 tem, portanto, 256 − 3 = 253 IPs utilizáveis.

IPv6, duas opções

Prefixo alocado pela Oracle → você recebe um /56
BYOIP (Bring Your Own IP) → você usa um prefixo IPv6 que já é seu  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Abra o console em Networking → Virtual Cloud Networks e veja a VCN onde estão as suas VMs. Confira três coisas:

Qual é o CIDR dela? Provavelmente um 10.0.0.0/16.
Quantas subnets ela tem, e com qual CIDR cada uma?
Ela é regional (a região aparece no topo do console).

Depois, na VM, rode ip route. A linha default via 10.0.0.1 mostra o segundo IP da subnet, o gateway padrão que você acabou de estudar. A teoria aparecendo na prática! 🎯
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
VCN = regional. Se uma questão falar de "VCN que abrange duas regiões", está errada. Para ligar regiões é preciso outro recurso (peering, que aparece mais adiante no curso).
Tamanho de /16 a /30: a /16 é a maior VCN possível e a /30 é a menor. Lembra que "número pequeno = rede grande".
3 IPs reservados: os dois primeiros e o último. Saiba dizer qual é a função de cada um.
Limite de 5 + 5: até 5 CIDRs IPv4 e até 5 IPv6.
CIDRs sem sobreposição: vale entre os blocos da própria VCN, e mais tarde vai valer também entre VCNs conectadas e a rede on-premises.
IPv6 alocado pela Oracle = /56.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Uma VCN pode abranger duas regiões? E três ADs?
Qual é o maior e o menor tamanho de CIDR permitido para uma VCN?
Na subnet 10.0.1.0/24, quais são os três IPs reservados e qual é a função de cada um?
Quantos blocos CIDR IPv4 uma VCN pode ter, e qual é a regra entre eles?
Ao usar IPv6 alocado pela Oracle, qual tamanho de prefixo você recebe?
## Referências
- Documentação oficial da OCI: link da página relacionada