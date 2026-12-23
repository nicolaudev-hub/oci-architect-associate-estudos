# Módulo 07 · Aula 09 — Dynamic Routing Gateway - Parte 1

> 📅 Data: 2026-12-22 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
O DRG é um roteador virtual que se conecta a vários tipos de rede através de attachments. Ele tem roteamento próprio, controlado por duas peças: as DRG route tables (para onde mandar o tráfego) e as route distributions (quais rotas cada tabela aprende). Ao criar um DRG, a OCI já gera automaticamente 2 route tables, 2 distribuições de importação e 1 de exportação.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Os tipos de attachment**

| Attachment | Liga o DRG a |
|---|---|
| VCN | Uma VCN |
| RPC (Remote Peering Connection) | O DRG de outra região (aula 7.6) |
| IPSec tunnel | A VPN Site-to-Site |
| Virtual circuit | O FastConnect |
| Loopback | Repassa tráfego entre um virtual circuit e um túnel IPSec dentro do mesmo DRG |

**Duas peças controlam o roteamento do DRG**
- DRG route tables → decidem para qual attachment o tráfego vai
- DRG route distributions → decidem quais rotas entram em cada tabela
  - Import → quais rotas a tabela aprende (importa)
  - Export → quais rotas o DRG anuncia para fora

⚠️ A DRG route table é diferente da route table da VCN (módulo 5). A da VCN fica na subnet e manda o tráfego para o DRG. A do DRG fica dentro dele e decide o próximo passo.

**O que é criado automaticamente com o DRG**

| Tipo | Quantas | Nomes |
|---|---|---|
| Route tables | 2 | Uma para os attachments de RPC, virtual circuit e IPSec; outra para os attachments de VCN |
| Import route distributions | 2 | "All routes" e "VCN routes" |
| Export route distribution | 1 | A padrão do DRG |

**Quem usa qual import (o ponto mais importante da aula)**

| Route table | Usa o import | Aprende |
|---|---|---|
| Dos attachments de RPC, virtual circuit e IPSec | VCN routes | Só as rotas das VCNs |
| Dos attachments de VCN | All routes | Todas as rotas (VCNs, RPC, VPN, FastConnect) |

**O exemplo da aula: um DRG com uma VCN e uma RPC**
- Tabela das RPC/VC/IPSec → 1 rota (a da VCN)
- Tabela das VCNs → 2 rotas (a da VCN e a da RPC)

**O que isso significa na prática:** as VCNs enxergam tudo, e todo mundo enxerga as VCNs. Mas o tráfego que chega por uma RPC, por uma VPN ou pelo FastConnect só tem rota para as VCNs, e não para os outros attachments desse mesmo grupo. Ou seja, por padrão, o DRG não faz "trânsito" entre, por exemplo, uma VPN e uma RPC.

  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Pense numa empresa com uma VCN na OCI, o data center ligado por VPN e uma filial ligada por FastConnect, tudo no mesmo DRG. Com a configuração padrão, a VCN conversa com o data center e com a filial, mas o data center não usa o DRG para chegar à filial. É exatamente o que a regra do import "VCN routes" provoca. Para mudar isso, é preciso alterar as route distributions, o que provavelmente vem nas próximas partes.

Dica de estudo: desenhe a tabela "quem importa o quê" no papel umas duas vezes. É o tipo de detalhe que a prova gosta de cobrar com cenários.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- DRG = roteador virtual, com 5 tipos de attachment: VCN, RPC, IPSec, virtual circuit e loopback.
- Loopback = repassa tráfego entre o virtual circuit e o IPSec dentro do mesmo DRG.
- Roteamento do DRG = route tables + route distributions (import e export).
- Criados automaticamente: 2 route tables + 2 imports + 1 export.
- A tabela de RPC/VC/IPSec importa só as rotas de VCN.
- A tabela de VCN importa todas as rotas.
- DRG route table ≠ route table da VCN.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os 5 tipos de attachment de um DRG? O que faz o loopback?
2. Qual é a diferença entre uma DRG route table e uma route distribution?
3. O que a OCI cria automaticamente quando você cria um DRG?
4. Num DRG com uma VCN e uma RPC, quantas rotas tem cada route table? Por quê?
5. Com a configuração padrão, o tráfego que chega por uma VPN consegue sair por uma RPC no mesmo DRG?
## Referências
- Documentação oficial da OCI: link da página relacionada
