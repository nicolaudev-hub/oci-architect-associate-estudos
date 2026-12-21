# Módulo 05 · Aula 11 — Demo Route Tables

> 📅 Data: 2026-12-20 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo mostra na prática o que vimos nas aulas 5.9 e 5.10: a rota local já liga as subnets sem nenhuma regra, e para a subnet privada sair para a internet é preciso criar um NAT Gateway, uma route table personalizada com a regra, e trocar a route table da subnet.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| 1. A rota local na prática

As duas subnets (pública e privada) usam a route table padrão, com 0 regras.
Mesmo assim, o instrutor fez SSH de uma instância para a outra. Isso funciona por causa da rota local implícita.

2. Criar a route table personalizada

Routing → Create Route Table → nome privateRT01
As regras são opcionais na criação. Como ainda não havia gateway, ela foi criada vazia.

3. Criar o NAT Gateway

Gateways → NAT Gateway → Create → nome NATGW01, com IP efêmero

4. Adicionar a regra

Na privateRT01 → Add Route Rules
Target type: NAT Gateway
Destination: 0.0.0.0/0
Target: NATGW01

5. Trocar a route table da subnet privada

Subnet privada → Actions → Edit → trocar a Default Route Table pela privateRT01 → salvar

6. Testar

SSH na instância privada → ping 9.9.9.9 (o DNS da Quad9) → ✅ responde

(Na transcrição aparece ssh -1, mas o certo é ssh -i, que indica o arquivo da chave privada.)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Esse é o roteiro exato para, no futuro, colocar o OSRM ou o backend do GPS numa subnet privada: subnet privada → NAT Gateway → privateRT com 0.0.0.0/0 → NAT → as VMs baixam atualizações sem estarem expostas à internet.

📝 Para o checklist

Coloque no demos-pendentes.md:

markdown
- [ ] 5.11 Route Tables (route table personalizada + NAT Gateway + trocar a RT da subnet + ping)

Essa demo depende das 5.7 e 5.8, então vale fazer as três em sequência, numa sessão só.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Subnet criada sem escolher route table → usa a padrão.
A ordem importa: primeiro o gateway, depois a regra (que precisa de um target) e, por fim, a associação à subnet.
Dá para trocar a route table de uma subnet depois de criada, ao contrário do tipo pública/privada.
Criar o NAT Gateway não basta. Sem a regra na route table apontando para ele, nada muda. Gateway sem rota = porta trancada sem caminho até ela.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Como as instâncias das duas subnets se comunicaram, se a route table tinha 0 regras?
Quais são os 3 passos para uma subnet privada sair para a internet?
Dá para trocar a route table de uma subnet que já existe? Como?
O que acontece se você criar o NAT Gateway mas não adicionar a regra na route table?
## Referências
- Documentação oficial da OCI: link da página relacionada