# Módulo 05 · Aula 12 — Internet Gateway

> 📅 Data: 2026-12-20 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
Ideia central

O Internet Gateway (IGW) é a porta da VCN para a internet, e funciona nos dois sentidos: as suas instâncias acessam a internet, e a internet consegue acessá-las. Para isso dar certo, a instância precisa cumprir três condições de rede, mais uma de segurança.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|   Ingress × Egress

Internet ──► VCN   = INGRESS (entrada)
VCN ──► Internet   = EGRESS  (saída)

O IGW suporta os dois, ou seja, é bidirecional.

As 3 condições para uma instância usar o IGW

✅ Estar numa subnet pública
✅ Ter um IP público
✅ A route table da subnet ter 0.0.0.0/0 → Internet Gateway

+ a 4ª condição, que é de segurança:
4. ✅ As portas abertas na security list ou no NSG

O instrutor alertou para isso: roteamento certo não basta, se a porta estiver fechada, nada passa.

Características

Só 1 IGW por VCN. Você não consegue criar mais de um.
Serviço gerenciado: a Oracle cuida de escala, alta disponibilidade e tolerância a falhas.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
As suas VMs cumprem as 4 condições, e é por isso que funcionam. Guarde essa lista como checklist de troubleshooting para quando for expor o GPS com o Caddy na A1. Se o site não abrir de fora, confira nesta ordem:

A A1 está numa subnet pública?
Ela tem IP público?
A route table tem 0.0.0.0/0 → IGW?
As portas 80/443 estão abertas na security list (ou NSG)?
⚠️ Bônus do mundo real: as portas também estão abertas no firewall da própria VM (iptables)? As imagens da OCI vêm com regras restritivas de fábrica, e isso derruba muita gente.

Esse passo a passo, da rede da nuvem até o firewall do sistema, é exatamente o tipo de raciocínio que impressiona em entrevista. 🎯
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
IGW = bidirecional (ingress + egress). NAT = só saída. Essa comparação cai muito.
1 IGW por VCN. Uma questão que fale em "vários IGWs para alta disponibilidade" está errada, porque ele já é altamente disponível.
Subnet privada não usa IGW. Mesmo que a route table aponte para ele, a VM não tem IP público, então não funciona.
As 4 condições (subnet pública + IP público + rota + porta aberta). Se uma questão disser "a VM não acessa a internet", procure qual das quatro está faltando.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a diferença entre tráfego ingress e egress? Quais o IGW suporta?
Quais são as 3 condições de rede para uma instância usar o IGW? E a 4ª, de segurança?
Quantos IGWs uma VCN pode ter? Por que não é preciso mais de um?
Uma VM numa subnet privada consegue usar o IGW? Por quê?
O seu site na A1 não abre de fora, mas a route table está certa. O que você checaria em seguida?
## Referências
- Documentação oficial da OCI: link da página relacionada