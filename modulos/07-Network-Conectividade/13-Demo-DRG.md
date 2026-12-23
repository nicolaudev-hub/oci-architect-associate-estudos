# Módulo 07 · Aula 13 — Demo: Dynamic Routing Gateway

> 📅 Data: 2026-12-22 · ⏱️ Duração: 19 min

## Resumo em 3 linhas
A demo junta toda a teoria do DRG no console: criar o DRG, ligar VCNs pelos dois lados (pelo DRG e pela VCN), escolher entre rotas por subnet ou pela VCN inteira, fazer remote peering (Singapura ↔ Monterrey) e, principalmente, ver as route distributions funcionando. Uma route table mostra a rota remota e a outra não, exatamente como a regra do import prevê. No fim, o instrutor edita um import statement para filtrar uma VCN específica.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar o DRG**
- Networking → Customer Connectivity → Dynamic Routing Gateway → Create → DRG-SIN
- A tela de detalhes mostra OCID, data de criação, compartment e se há redundância

**2. Os attachments (revisão)**
- VCN, virtual circuit (FastConnect), IPSec (VPN), RPC
- Loopback: segundo o instrutor, combina FastConnect e VPN no mesmo DRG para criptografar o tráfego do FastConnect (tema avançado)
- Cross-tenancy: liga uma VCN de outra tenancy, e exige permissões de IAM (tema avançado)

**3. A aba Routing**
- Import route distributions autogeradas: "all routes" e "VCN routes"
- Export: a default do DRG
- Definição do instrutor: a route distribution funciona como um filtro que controla quais rotas dinâmicas entram e saem das DRG route tables
- Sem nenhum attachment, as route tables ficam vazias

**4. Ligar a primeira VCN (pelo lado do DRG)**
- DRG → Attachments → Create VCN attachment → Attach-10 (VCN 10.0.0.0/16)
- Opções do attachment:
  - DRG route table → a padrão para VCN
  - VCN route table → para transit routing (tema avançado)
  - VCN route type → anunciar os CIDRs das subnets ou o CIDR da VCN inteira
- Resultado (route type = subnets) → aparecem as rotas das 2 subnets

**5. Ligar a segunda VCN (pelo lado da VCN)**
- VCN 172.16.0.0/16 → Gateways → Dynamic Routing Gateway attachment → Attach-172
- Para uma VCN de outra tenancy, você informaria o OCID
- Resultado → a tabela mostra as subnets das duas VCNs
- Também dá para adicionar rotas estáticas manualmente

**6. Trocar o route type para "VCN CIDR"**
- Editar o Attach-172 → VCN CIDR blocks → a tabela passa a mostrar um único bloco /16 em vez das subnets

**7. Baixar as rotas**
- Botão Download route rules → um arquivo JSON

**8. Remote peering: Singapura ↔ Monterrey**
- Criar a RPC no DRG-SIN e copiar o OCID dela
- Em Monterrey (DRG e RPC já existiam): status "attached, mas não peered"
- Establish Connection → região Singapura → colar o OCID → "Peered" nos dois lados

**9. As route distributions na prática ⭐**
- Route table dos VCN attachments → mostra as rotas remotas de Monterrey (192.168.0.0/24), porque importa "all routes"
- Route table de RPC/VC/IPSec → não mostra as rotas de Monterrey, porque importa só "VCN routes"
- Lógica do instrutor: o tráfego que sai de uma VCN pode precisar ir para outra VCN ou para outra região. O tráfego que chega por uma RPC normalmente não precisa "voltar" para outra RPC.

**10. Editar um import statement**
- "VCN routes" → statement com match por attachment type = VCN (todas as VCNs)
- Mudado para attachment específico → Attach-172 → a route table passa a mostrar só as rotas dessa VCN
- O "all routes" tem um statement de match all
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O passo 9 é a melhor prova de que a regra da aula 7.9 não é decoreba: você vê duas route tables do mesmo DRG com conteúdos diferentes por causa do import distribution de cada uma. Se na prova aparecer "por que a rota X não aparece na tabela Y?", a primeira coisa a checar é qual import distribution aquela tabela usa.

E o passo 10 mostra o "menor privilégio" aplicado ao roteamento: em vez de deixar todas as VCNs aprenderem tudo, você filtra quais rotas cada tabela pode conhecer.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- DRG fica em Networking → Customer Connectivity.
- Dá para ligar a VCN pelo DRG ou pela VCN (aba Gateways). Dá no mesmo.
- O DRG é independente: os gateways nativos da VCN (IGW, NAT, SGW) são apagados com ela, mas o DRG não. Ele pode ser desligado de uma VCN e ligado a outra.
- VCN route type: subnets (uma rota por subnet) ou VCN CIDR (uma rota para a VCN inteira).
- Attached ≠ peered. A RPC precisa do "Establish Connection" com o OCID da outra ponta.
- Route distribution = filtro das rotas dinâmicas. O match pode ser por tipo de attachment (ex.: todas as VCNs) ou por um attachment específico.
- Cross-tenancy exige permissões de IAM.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as duas formas de ligar uma VCN a um DRG?
2. Qual é a diferença entre os route types "subnets" e "VCN CIDR"?
3. Depois do remote peering, por que a rota de Monterrey apareceu numa route table do DRG e não na outra?
4. O que acontece com o DRG quando você apaga a VCN a que ele estava ligado?
5. Como você faria uma DRG route table aprender as rotas de apenas uma VCN específica?
## Referências
- Documentação oficial da OCI: link da página relacionada
