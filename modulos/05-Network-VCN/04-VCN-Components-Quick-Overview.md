# Módulo 05 · Aula 4 — VCN Components Quick Overview

> 📅 Data: 2026-12-18 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
Esta aula é um mapa geral dos componentes de uma VCN. Cada um será aprofundado nas próximas aulas, mas aqui você precisa entender para que serve cada peça e onde ela se encaixa: dividir a rede, rotear o tráfego, configurar as instâncias, proteger e sair da VCN.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| O mapa completo

VCN 10.0.0.0/16
├── Subnet 10.0.1.0/24  (pública)  ← route table + security list + DHCP options
│     └── VMs (cada uma com uma VNIC ← NSG)
├── Subnet 10.0.2.0/24  (privada)
└── Gateways: Internet | NAT | Service
Componente	Função	Analogia da aula
Subnet	Divide a VCN em redes menores, e é onde as VMs moram	Os cômodos da casa
Route Table	Define por onde o tráfego vai até cada destino	O guarda de trânsito no cruzamento
DHCP Options	Entrega configurações automáticas às instâncias no boot (como o DNS)	—
Security List	Regras de entrada e saída, aplicadas à subnet	—
NSG	Regras de entrada e saída, aplicadas à VNIC (placa de rede da VM)	—
Gateways	As portas de saída da VCN	O portão de casa para ir ao mercado

Subnet = unidade de configuração. O que você associa a uma subnet (route table, security list, DHCP options) vale para todas as VMs dentro dela.

Tipos de subnet: pública e privada.

Os 3 gateways apresentados

Gateway	Para quê
Internet Gateway	Acesso à internet nos dois sentidos (subnet pública)
NAT Gateway	Instâncias da subnet privada saem para a internet, mas ninguém de fora entra
Service Gateway	Acesso aos serviços da Oracle (como o Object Storage) sem passar pela internet  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Internet Gateway: as suas VMs têm IP público, então estão numa subnet pública com rota 0.0.0.0/0 → Internet Gateway. Confira em VCN → Route Tables.
Security List: é onde você liberava o seu IP para SSH antes do Tailscale, e onde vai abrir as portas 80/443 para o Caddy na A1.
Service Gateway: quando fizermos o backup no Object Storage, ele é o caminho ideal, porque o backup não sai para a internet.
NSG: para o Caddy, dá para criar um NSG "web" só com as portas 80/443 e aplicá-lo apenas na VNIC da A1, em vez de abrir na subnet inteira. Isso é menor privilégio aplicado à rede, a mesma ideia do IAM
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Security List × NSG: essa diferença cai muito.
Security List → subnet: vale para todas as VMs da subnet.
NSG → VNIC: vale só para as VMs que você escolher, o que é mais granular.
Toda VCN já vem com uma route table padrão, e também com uma security list e DHCP options padrão.
NAT × Internet Gateway: o NAT só deixa sair, enquanto o IGW permite entrada e saída. Se a questão falar em "subnet privada precisa baixar atualizações", a resposta é NAT Gateway.
Service Gateway = tráfego para os serviços da Oracle sem ir para a internet pública. Se a questão falar em "acessar Object Storage de forma privada", é ele.
O diagrama da aula também mostrava o data center do cliente (CPE). A conexão on-premises vai aparecer nas próximas aulas.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Por que a subnet é chamada de "unidade de configuração"?
Qual é a diferença entre Security List e NSG em relação a onde cada um é aplicado?
Uma VM numa subnet privada precisa baixar pacotes da internet. Qual gateway ela usa?
Para que serve o Service Gateway, e qual é a vantagem dele em relação ao Internet Gateway?
Para abrir as portas 80/443 só na A1, você usaria Security List ou NSG? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada