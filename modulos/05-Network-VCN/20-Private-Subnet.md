# Módulo 05 · Aula 20 — Private Subnet

> 📅 Data: 2026-12-20 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
Numa subnet privada, as VMs só têm IP privado, porque a subnet proíbe IP público. Para essas VMs falarem com o mundo de fora, existem dois caminhos: o NAT Gateway para a internet e o DRG para a rede on-premises (o data center da empresa).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Subnet privada = proibição de IP público. As VMs recebem apenas IP privado, sem exceção.

As saídas da subnet privada

Precisa falar com...	Usa	Direção
Internet (patches, atualizações)	NAT Gateway	Só de dentro para fora
Rede on-premises	DRG (Dynamic Routing Gateway)	Os dois sentidos, via VPN ou FastConnect
Serviços da Oracle (Object Storage)	Service Gateway (aula 5.16)	Privado, pela rede da Oracle

Exemplo de route table da subnet privada

Destino	Target
0.0.0.0/0	NAT Gateway
CIDR do data center (ex.: 172.16.0.0/16)	DRG

Os dois destinos se sobrepõem, mas o mais específico vence: o tráfego para 172.16.x.x vai pelo DRG, e o resto vai pelo NAT.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Na arquitetura ideal do GPS: o Caddy fica na subnet pública, e o OSRM e o backend Java ficam na subnet privada, com saída pelo NAT para atualizações e backup pelo SGW. Assim, nenhum serviço interno fica exposto.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Subnet privada → nunca tem IP público.
Internet a partir da privada → NAT Gateway, nunca o IGW.
On-premises → DRG. Ele vai ter uma aula própria, mas já guarde: DRG = ponte com o data center.
Lembra do wizard da aula 5.8? A opção 2 (com VPN site-to-site) criava exatamente esse DRG, ligado ao CPE do cliente.
## Perguntas para revisão
Por que uma VM numa subnet privada não pode ter IP público?
Qual gateway uma VM privada usa para (a) baixar patches, (b) falar com o data center da empresa, (c) acessar o Object Storage?
Uma route table tem 0.0.0.0/0 → NAT e 172.16.0.0/16 → DRG. Para onde vai um pacote com destino 172.16.4.9? Perguntas escritas por mim para testar o entendimento. 

## Referências
- Documentação oficial da OCI: link da página relacionada