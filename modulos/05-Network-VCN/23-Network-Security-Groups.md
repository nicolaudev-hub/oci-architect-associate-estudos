# Módulo 05 · Aula 23 — Network Security Group

> 📅 Data: 2026-12-20 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
O NSG é um firewall virtual formado por duas coisas: um conjunto de regras (de entrada e de saída) e as VNICs às quais ele é aplicado. O grande diferencial é que uma regra pode usar outro NSG como origem ou destino, o que permite criar regras por função (web, app, banco) em vez de por IP.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| O NSG é formado por duas partes

Regras de segurança (ingress e egress)
As VNICs às quais ele se aplica

Quem suporta NSG: além das instâncias, também Load Balancer, mount target (do File Storage) e API Gateway, entre outros.

Regra de entrada (ingress) → o tráfego chega na VNIC

Campo	Opções
Source type	CIDR, Service ou NSG
Source	O CIDR, o serviço ou o NSG de origem
IP protocol	TCP, UDP, ICMP…
Source port range	Opcional
Destination port range	Opcional (por exemplo, 22 para SSH)

Regra de saída (egress) → o tráfego sai da VNIC. A lógica é a mesma, mas com destination type: CIDR, Service ou NSG.

A transcrição cita "RDP, SSH e ICMP" como protocolos, mas o mais preciso é: o protocolo é TCP, UDP ou ICMP. SSH é TCP na porta 22, e RDP é TCP na porta 3389.

Stateful × Stateless

	Stateful	Stateless
Resposta	Liberada automaticamente	Você precisa criar a regra de volta
Como funciona	Rastreia a conexão (connection tracking)	Avalia cada pacote isoladamente
Exemplo	Ingress na porta 80 → a resposta sai sozinha	Ingress na porta 80 + uma egress para a resposta

Caso de uso: NSG por camada

NSG-WEB (3 VMs web) ──► NSG-APP (2 VMs app)
Regra de ingress do NSG-APP: source = NSG-WEB

O app aceita tráfego de qualquer VM que esteja no NSG-WEB, sem que você precise saber os IPs. Se você colocar uma 4ª VM web, ela já é liberada automaticamente.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Para o GPS na A1:

Crie um NSG-WEB com ingress TCP 80 e 443 de 0.0.0.0/0 e aplique só na VNIC da A1. As E2 continuam fechadas, porque a regra não está na subnet inteira. Isso é menor privilégio.

Pensando à frente (arquitetura em camadas):

NSG-WEB → Caddy
NSG-APP → backend Java + OSRM, aceitando tráfego só de NSG-WEB

Mesmo que alguém descubra o IP do backend, o tráfego que não vier do Caddy é bloqueado.

Numa entrevista: "Eu uso NSGs por camada e referencio um NSG no outro, em vez de fixar IPs. Assim, a regra continua valendo quando a infraestrutura escala." 🎯
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
NSG → VNIC (e outros recursos, como LB e API Gateway). Security List → subnet.
Source/destination type do NSG: CIDR, Service ou NSG. Usar um NSG como origem é o grande diferencial. A Security List não tem essa opção, e isso provavelmente vai aparecer na próxima aula.
Stateful = a resposta volta sozinha. Stateless = você precisa liberar a volta.
Até 5 NSGs por VNIC (aula 5.22).
As portas de origem e destino são opcionais.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quais são as duas partes que compõem um NSG?
Quais são os três tipos de origem possíveis numa regra de ingress do NSG?
Qual é a diferença entre regra stateful e stateless? Numa regra stateless de entrada na porta 80, o que mais você precisa criar?
Como você liberaria a camada de app para receber tráfego só da camada web, sem usar IPs?
Além das instâncias, cite dois recursos que suportam NSG.
## Referências
- Documentação oficial da OCI: link da página relacionada