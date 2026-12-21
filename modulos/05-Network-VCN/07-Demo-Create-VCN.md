# Módulo 05 · Aula 7 — Demo Create VCN Manually

> 📅 Data: 2026-12-18 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Criar uma VCN manualmente gera só a estrutura mínima: a VCN e os seus componentes padrão (route table, security list e DHCP options). Subnets e gateways não são criados: você precisa adicionar cada um depois.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|   |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
Passo a passo da demo
Menu → Networking → Virtual Cloud Networks
⚠️ Antes de clicar em criar, confira a região e o compartment certos.
Create VCN:
Nome: demovcn01
IPv4 CIDR: 10.0.0.0/16 → Add to list
DNS hostnames: vem marcado. Se você não preencher o DNS label, ele é gerado a partir do nome da VCN (e cortado, se o nome for longo).
IPv6 e tags: ignorados na demo.
Create VCN
🔎 O que aparece depois de criada
Aba	O que tem
IP administration	O CIDR 10.0.0.0/16 + as DHCP options padrão (DNS: Internet and VCN Resolver)
Subnets	❌ Nenhuma
Gateways	❌ Nenhum
Routing	Route table padrão, com zero regras
Security	Security list padrão, já com regras
VLANs	Nenhuma
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Segurança: a security list padrão deixa a porta 22 aberta para a internet inteira. As suas VCNs provavelmente nasceram assim. Agora que o acesso é pelo Tailscale, vale conferir se essa regra ainda existe e removê-la, para que só o Tailscale dê acesso por SSH. Esse é o Blue Team que você queria no lab. 🛡️
Prática: criar uma VCN não custa nada. É uma ótima chance de seguir a dica do módulo 4 e replicar a demo num compartment de testes. Depois, é só apagar.
"Save as stack" é a ponte para o Terraform da trilha DevOps: o que você clicou vira código.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Toda VCN precisa de pelo menos 1 CIDR IPv4, mesmo sendo dual stack (IPv4 + IPv6).
Criação manual ≠ wizard. O manual não cria subnets nem gateways, só os três padrões.
A route table padrão nasce vazia, então sem uma regra você não sai para a internet, mesmo criando um gateway depois.
A security list padrão já vem com regras. A transcrição trocou "ingress" por "egress" no fim, então guarde a versão correta:
Entrada (ingress): SSH (porta 22) liberado de qualquer lugar (0.0.0.0/0) e algumas regras de ICMP
Saída (egress): tudo liberado para qualquer destino
Save as stack → dá para salvar a configuração como um stack do Resource Manager, que usa Terraform por baixo dos panos.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
O que a OCI cria automaticamente quando você cria uma VCN manualmente? O que não cria?
Por que, só com a route table padrão, uma VM não chega à internet?
Quais são as regras de entrada da security list padrão? Que risco elas trazem?
Para que serve a opção "Save as stack"?
## Referências
- Documentação oficial da OCI: link da página relacionada