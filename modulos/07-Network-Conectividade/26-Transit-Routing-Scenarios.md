# Módulo 07 · Aula 26 — Cenários de transit routing

> 📅 Data: 2026-12-23 · ⏱️ Duração: 16 min

## Resumo em 3 linhas
Transit routing resolve este problema: a rede on-premises precisa falar com várias VCNs, mas criar uma VPN ou um FastConnect para cada uma seria caro e trabalhoso. A solução é a topologia hub-and-spoke: uma única conexão on-premises chega a uma VCN central (o hub), e as outras VCNs (os spokes) se ligam ao hub por local peering. O tráfego passa "em trânsito" pelo hub. Para isso funcionar, são precisas 6 route tables, incluindo route tables associadas ao próprio DRG e aos LPGs.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O problema**
- 3 departamentos, cada um com a sua VCN, e todos precisam acessar o on-premises
- Uma VPN ou um FastConnect para cada VCN = mais custo + mais trabalho de administração

**A solução: hub-and-spoke**

    On-premises (172.16.0.0/12)
         │  1 VPN ou FastConnect
    Hub VCN (10.0.0.0/16) ── DRG
      ├── LPG-H1 ══ LPG1 ── Spoke 1 (192.168.0.0/24)
      └── LPG-H2 ══ LPG2 ── Spoke 2 (192.168.1.0/24)

- O hub se conecta ao on-premises com uma única VPN ou FastConnect
- Os spokes fazem local peering com o hub
- Condição: o hub e todos os spokes precisam estar na mesma região (mas podem estar em tenancies diferentes)

**As 6 route tables**

| # | Route table de | Destino | Próximo salto |
|---|---|---|---|
| 1 | Subnet do Spoke 1 | 172.16.0.0/12 (on-premises) e 10.0.0.0/16 (hub) | LPG1 |
| 2 | Subnet do Spoke 2 | 172.16.0.0/12 e 10.0.0.0/16 | LPG2 |
| 3 | DRG (route table da VCN associada ao DRG attachment) | 192.168.0.0/24 → LPG-H1 · 192.168.1.0/24 → LPG-H2 | LPGs do hub |
| 4 | Subnet do hub | 172.16.0.0/12 → DRG · 192.168.0.0/24 → LPG-H1 · 192.168.1.0/24 → LPG-H2 | DRG e LPGs |
| 5 | LPG-H1 | 172.16.0.0/12 | DRG |
| 6 | LPG-H2 | 172.16.0.0/12 | DRG |

**Como ler o caminho:** um pacote do Spoke 1 para o on-premises sai pela LPG1 → chega ao hub pela LPG-H1 → a route table da LPG-H1 manda para o DRG → o DRG manda pela VPN/FastConnect. Na volta, o pacote chega ao DRG → a route table associada ao DRG attachment manda para a LPG-H1 → e daí para o Spoke 1.

**No console**

| Onde | Como | Detalhe |
|---|---|---|
| DRG | DRG → VCN attachment → Edit → Show Advanced Options → VCN route table | Começa como "None". Depois de associada, dá para trocar a route table, mas não dá para voltar para "None". Só use para transit routing |
| LPG | Create LPG → Show Advanced Options → associar uma route table | As regras dessa route table precisam ter como target um DRG ou um private IP. Qualquer outro dá erro |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Este é o cenário mais "de empresa" do módulo inteiro, e o melhor para treinar o raciocínio de route table. Uma dica de estudo: pegue o diagrama, escolha um pacote (do Spoke 2 para o on-premises, por exemplo) e siga o caminho salto por salto, perguntando em cada ponto "qual route table decide agora?". Faça o caminho de ida e o de volta. Se conseguir explicar as 6 tabelas sem olhar, você domina o assunto.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Transit routing = hub-and-spoke: uma conexão on-premises compartilhada por várias VCNs através do hub.
- O hub e os spokes precisam estar na mesma região. Tenancies diferentes são permitidas.
- Uma route table pode ser associada ao DRG attachment e aos LPGs, não só às subnets. Esse é o "segredo" do transit routing.
- Route table de LPG → target só DRG ou private IP.
- A VCN route table do DRG attachment, depois de associada, não volta para "None".
- O target "private IP" permite colocar um firewall (NVA) no hub para inspecionar o tráfego (aula 7.12).
- Este cenário usa LPGs. Com o DRG atualizado (v2), dá para montar hub-and-spoke ligando todas as VCNs ao mesmo DRG (aula 7.12).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que problema o transit routing resolve?
2. Qual é a condição de região para o hub e os spokes? Eles podem estar em tenancies diferentes?
3. Por que é preciso associar uma route table aos LPGs do hub? Para onde ela aponta?
4. Que targets são permitidos numa route table associada a um LPG?
5. Siga o caminho de um pacote do Spoke 2 para o on-premises: por quais componentes ele passa e qual route table decide em cada salto?
## Referências
- Documentação oficial da OCI: link da página relacionada
