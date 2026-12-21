# Módulo 05 · Aula 22 — VCN Security

> 📅 Data: 2026-12-20 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A segurança da VCN funciona em camadas. A aula apresenta as estratégias disponíveis e foca nos dois firewalls virtuais da OCI: a Security List, que protege a subnet, e o NSG (Network Security Group), que protege a VNIC de cada instância.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| As estratégias de segurança de rede

Estratégia	O que faz
Subnets públicas/privadas	Decide quem pode ter IP público
Security Lists e NSGs	Firewalls virtuais: regras de entrada e saída
Firewall na instância	Regras no próprio sistema operacional (iptables, firewalld)
Políticas de IAM	Controlam quem pode configurar VCNs, subnets, security lists e NSGs
Route tables e gateways	Controlam por onde o tráfego pode passar
Security Zones	Garantem que os recursos sigam as boas práticas da Oracle

Security Zones

Ficam sempre associadas a um compartment.
Não permitem IP público, então só subnets privadas.

A analogia do condomínio

CONDOMÍNIO = Subnet
  Guarda do portão = Security List   (vale para TODOS)
  Casa A ─ guarda próprio = NSG      (vale só para aquela casa)
  Casa B ─ guarda próprio = NSG
Security List → subnet, valendo para todas as VMs dela
NSG → VNIC, valendo para as VMs que você escolher

Uso e limites

Dá para usar só Security List, só NSG ou os dois juntos.
Até 5 security lists por subnet
Até 5 NSGs por VNIC
Toda VCN nasce com uma security list padrão, assim como a route table padrão.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
O seu lab já tem várias camadas de defesa em profundidade (defense in depth):

Camada	No seu lab
Rede da nuvem	Security list das VCNs
Acesso administrativo	Tailscale, com SSH fora da internet pública
Sistema operacional	iptables nas VMs
Quem configura	IAM, com o seu usuário admin

Isso também explica a recomendação de remover a regra de SSH aberto para 0.0.0.0/0 da security list padrão (demo 5.7). Com o Tailscale, essa regra virou superfície de ataque desnecessária.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Security List = subnet. NSG = VNIC. Essa é a diferença que cai.
Limite de 5 + 5: 5 security lists por subnet e 5 NSGs por VNIC.
Security Zone → sem IP público, associada a um compartment.
IAM não filtra pacotes. Ele controla quem pode mudar as regras de rede.
⚠️ Cuidado com a analogia: ela é ótima para lembrar onde cada um se aplica, mas engana sobre como as regras são avaliadas. No condomínio, você precisa passar pelos dois guardas. Na OCI, quando uma VNIC tem security list e NSG, vale a união das regras: o tráfego passa se qualquer uma delas permitir. As próximas aulas devem aprofundar isso, mas é uma pegadinha clássica.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Cite quatro estratégias de segurança de rede na OCI.
Qual é a diferença entre Security List e NSG quanto a onde cada um é aplicado?
Quantas security lists uma subnet pode ter? E quantos NSGs uma VNIC pode ter?
O que é uma Security Zone, e que restrição ela impõe?
Por que a analogia do condomínio pode enganar sobre como as regras são avaliadas?
## Referências
- Documentação oficial da OCI: link da página relacionada