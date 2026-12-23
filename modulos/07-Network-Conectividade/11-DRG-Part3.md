# Módulo 07 · Aula 11 — Dynamic Routing Gateway - Parte 3

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
A parte 3 detalha as route distributions. O import decide quais rotas anunciadas pelos attachments entram em cada DRG route table, e o export decide quais rotas o DRG anuncia para cada attachment. A aula também apresenta o ECMP (balanceamento entre vários links) e a regra de desempate quando duas rotas disputam o mesmo destino.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Import route distribution**
- Define como as rotas anunciadas pelos attachments entram na DRG route table
- É uma lista de statements, cada um com um critério de correspondência (match criteria)
  - Ex.: "all" → todas as rotas anunciadas pelos attachments entram na tabela
- Fluxo: o statement corresponde a um attachment → as rotas daquele attachment são importadas dinamicamente para a route table associada à distribuição
- Cada statement tem um número: quanto menor o número, maior a prioridade

**Export route distribution**
- É o inverso: define quais rotas da route table são anunciadas para os attachments
- O DRG nasce com 1 export distribution padrão
- ⚠️ Exceção: rotas aprendidas de um túnel IPSec ou de um virtual circuit nunca são exportadas para outro túnel IPSec ou virtual circuit

**ECMP (Equal-Cost Multi-Path)**
- Desligado por padrão
- Habilitado por DRG route table
- Faz balanceamento de carga entre vários virtual circuits do FastConnect ou vários túneis IPSec, usando BGP

**Conflito de rotas: quem vence**
1. Estática sempre vence a dinâmica
2. Entre dinâmicas, desempata o AS path (VCN e estáticas têm AS path vazio; IPSec e virtual circuit têm AS path preenchido)

**Ordem de prioridade**

| Prioridade | Origem da rota |
|---|---|
| 1ª | Estática |
| 2ª | VCN |
| 3ª | Virtual circuit (FastConnect) |
| 4ª | Túnel IPSec (VPN) |
| 5ª | RPC |

Macete: E-V-C-I-R → "É Verdade, Comece Indo Rápido"

**O exemplo da aula (DRG com uma VCN e uma RPC, configuração padrão)**

| Route table | Antes dos attachments | Depois dos attachments |
|---|---|---|
| Dos attachments de VCN | Vazia | Dinâmicas: VCN + RPC |
| Dos outros attachments (RPC) | Vazia | Dinâmicas: só a VCN (uma entrada por subnet; 2 subnets = 2 rotas) |

Nenhuma rota estática aparece se você não criar à mão. É o comportamento padrão da aula 7.9 aparecendo na prática: a tabela das VCNs aprende tudo, e a dos outros attachments aprende só as VCNs. Esse padrão pode ser mudado criando import distributions e route tables próprias.
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que a ordem de prioridade faz sentido técnico: entre um FastConnect e uma VPN para o mesmo destino, o FastConnect ganha, e ele é justamente o link dedicado e mais rápido. A VPN fica como reserva (backup), um desenho muito comum em empresas: FastConnect como principal e VPN como contingência, pelo mesmo DRG.

E o ECMP é o contrário do backup: em vez de um link principal e outro de reserva, ele usa os dois ao mesmo tempo, dividindo o tráfego.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Import = o que entra na tabela. Export = o que o DRG anuncia para fora.
- Statements: o menor número tem a maior prioridade.
- Rotas de IPSec/virtual circuit nunca são exportadas para outro IPSec/virtual circuit.
- ECMP: desligado por padrão, ligado por route table, balanceia vários FastConnects ou túneis IPSec via BGP.
- Estática > dinâmica, sempre.
- Prioridade: Estática → VCN → Virtual circuit → IPSec → RPC.
- Dinâmica × dinâmica → desempate pelo AS path.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre import e export route distribution?
2. Num import distribution com dois statements, o de número 10 e o de número 20, qual tem prioridade?
3. Uma rota aprendida por um túnel IPSec pode ser exportada para um virtual circuit?
4. O que é ECMP? Ele vem ligado? Onde se habilita?
5. Uma rota para o mesmo destino chega por um virtual circuit e por um túnel IPSec. Qual vence? E se existir uma rota estática para esse destino?
## Referências
- Documentação oficial da OCI: link da página relacionada
