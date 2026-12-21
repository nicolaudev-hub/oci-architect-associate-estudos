# Módulo 05 · Aula 14 — NAT Gateway

> 📅 Data: 2026-12-20 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
O NAT Gateway (Network Address Translation) dá acesso à internet para instâncias de uma subnet privada, que não têm IP público, mas só de dentro para fora. A instância inicia a conexão e recebe a resposta. Nenhuma conexão iniciada da internet consegue entrar.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Unidirecional

VM privada ──► Internet        ✅ (a VM inicia)
VM privada ◄── resposta        ✅ (resposta ao que ela pediu)
Internet ──► VM privada        ❌ (bloqueado)

Qual IP aparece para a internet? A VM privada não tem IP público, então o tráfego sai com o IP público do NAT Gateway. É daí que vem o nome tradução de endereço: o IP privado é trocado pelo público do NAT.

IP público do NAT, duas opções

Tipo	Característica
Efêmero	A Oracle atribui, e ele não é permanente
Reservado	Um IP seu, fixo, que você reservou antes

Características

Tráfego suportado: TCP, UDP e ICMP (ping)
Gerenciado e altamente disponível. Antes existia a "NAT instance", hoje é o NAT Gateway.
20.000 conexões simultâneas
Bloquear tráfego: um botão que bloqueia todo o tráfego que passa pelo NAT, independentemente de route rules e security rules. Funciona como um "interruptor de emergência".

Roteamento: a subnet privada precisa de uma route table com 0.0.0.0/0 → NAT Gateway, como na demo 5.11.

Só serve a própria VCN

❌ VCN pareada (peering) não usa o NAT de outra VCN.
❌ A rede on-premises conectada não usa o NAT da VCN.
✅ Só os recursos da VCN onde o NAT está.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
IP reservado na prática: imagine que o backend do GPS, numa subnet privada, precisa chamar uma API externa que só aceita IPs liberados (allowlist). Com IP efêmero, o IP pode mudar e quebrar a integração. Com IP reservado no NAT, você libera um IP fixo e pronto. Isso acontece muito em empresa, com bancos, gateways de pagamento e parceiros.
Segurança: "Block traffic" é uma resposta rápida a incidente. Se uma VM privada for comprometida e começar a mandar dados para fora (exfiltração), você corta a saída de todas com um clique. É o Blue Team de novo. 🛡️
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
NAT = unidirecional × IGW = bidirecional. Esta é a comparação da prova.
Caso de uso clássico: banco de dados na subnet privada baixando patches → NAT Gateway.
Source IP = IP público do NAT Gateway, não o da instância.
Block traffic bloqueia tudo, mesmo que as rotas e as regras de segurança permitam.
VCN pareada e on-premises não usam o NAT de outra VCN. Essa é uma pegadinha comum.
20.000 conexões simultâneas: um número que pode aparecer.
Efêmero × reservado: se a questão pedir um "IP de saída fixo", a resposta é reservado.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Uma VM na subnet privada consegue baixar atualizações? Um servidor da internet consegue iniciar uma conexão com ela?
Que IP de origem a internet vê quando uma VM privada sai pelo NAT?
Qual é a diferença entre IP efêmero e reservado no NAT? Quando o reservado é necessário?
O que faz o recurso "block traffic"? Ele respeita as route rules?
Uma VCN pareada pode usar o NAT Gateway da sua VCN? E a rede on-premises?
## Referências
- Documentação oficial da OCI: link da página relacionada