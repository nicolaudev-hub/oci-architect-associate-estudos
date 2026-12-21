# Módulo 05 · Aula 21 — Demo Private Subnet 

> 📅 Data: 2026-12-20 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
A demo cria uma subnet privada na VCN manual (demovcn01) e responde a uma pergunta importante: se a subnet não tem nenhuma saída, como acesso as VMs dela? São dois caminhos: o Bastion Service e o Cloud Shell com rede privada.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| 1. Criar a subnet privada

VCN demovcn01 → Subnets → Create Subnet
Nome: demo-private-subnet-01 (o DNS label foi cortado por ser longo demais)
Tipo: regional
CIDR: 10.0.1.0/24
Subnet access: Private
DHCP options e security list: padrão

2. Como acessar uma subnet sem saída nenhuma?

Opção	Como funciona
Bastion Service	Um serviço gerenciado da OCI que permite conectar de fora a recursos em subnets privadas
Cloud Shell com rede privada	O Cloud Shell é conectado à subnet privada e passa a se comportar como um recurso dentro dela

3. Conectar o Cloud Shell à subnet

Cloud Shell → Network → Ephemeral private network setup → VCN demovcn01 → subnet demo-private-subnet-01 → Use as active connection
⚠️ Isso só funciona na sua home region.

4. Criar a instância private01

Na subnet privada, a opção "Automatically assign public IPv4" fica desabilitada, como esperado.
Resultado: só o IP privado 10.0.1.121

5. Testar

bash
ssh -i <chave privada> opc@10.0.1.121
opc é o usuário padrão das instâncias Oracle Linux.
✅ Conectou pelo IP privado, porque o Cloud Shell e a VM estão na mesma subnet e a security list padrão libera SSH.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
O Tailscale faz o papel do Bastion no seu lab. Os dois resolvem o mesmo problema: acessar máquinas sem expor o SSH para a internet. A diferença é que o Bastion é nativo da OCI e o Tailscale é uma VPN mesh, que funciona em qualquer nuvem. Saber comparar os dois numa entrevista mostra visão de arquitetura.
Ordem das demos: as demos do módulo 5 constroem o mesmo ambiente passo a passo, mas os vídeos não estão na ordem lógica. No checklist, siga esta sequência:
5.7 VCN manual → 5.8 Wizard → 5.21 Private Subnet → 5.19 Public Subnet
→ 5.11 Route Tables → 5.13 IGW → 5.15 NAT → 5.17 SGW
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Acessar uma VM numa subnet privada sem IP público → Bastion Service ou Cloud Shell com rede privada.
Cloud Shell com rede privada só funciona na home region. Detalhe de prova.
Usuário padrão do Oracle Linux = opc. No Ubuntu, é ubuntu.
Manual × wizard: a demovcn01 (manual) começou vazia e foi sendo construída aos poucos nas demos. A demovcnwizard já veio pronta.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quais são as duas formas de acessar uma VM numa subnet privada sem saída para a internet?
Qual é a limitação do Cloud Shell com rede privada?
Qual é o usuário padrão das instâncias Oracle Linux?
Compare o Bastion Service da OCI com o Tailscale do seu lab.
## Referências
- Documentação oficial da OCI: link da página relacionada