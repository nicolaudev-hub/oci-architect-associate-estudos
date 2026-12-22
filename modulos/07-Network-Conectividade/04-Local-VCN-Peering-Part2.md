# Módulo 07 · Aula 04 — Local VCN Peering - Parte 2

> 📅 Data: 2026-12-22 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A parte 2 mostra como montar o local peering nas duas formas. Com LPG, cada VCN precisa do seu LPG, e os dois são conectados entre si. Com DRG, basta um único DRG ligado às duas VCNs. Nas duas formas, três coisas são obrigatórias: CIDRs que não se sobrepõem, regras nas route tables dos dois lados e regras de segurança.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Pré-requisito: CIDRs sem sobreposição**
- Exemplo da aula: VCN 1 = 10.0.0.0/16 e VCN 2 = 192.168.0.0/16 → podem ser pareadas ✅

**Forma 1: com LPG**

VCN 1 (10.0.0.0/16) ── LPG-1 ══ conexão ══ LPG-2 ── VCN 2 (192.168.0.0/16)

1. Criar um LPG em cada VCN (2 no total)
2. Criar a conexão entre os dois LPGs
3. Route tables nos dois lados:

| Route table da | Destino | Target |
|---|---|---|
| VCN 1 | 192.168.0.0/16 (VCN 2) | LPG-1 |
| VCN 2 | 10.0.0.0/16 (VCN 1) | LPG-2 |

4. Security rules (security list ou NSG) liberando o tráfego entre as duas VCNs

**Forma 2: com DRG**

VCN 1 ──┐
        ├── DRG (um só, ligado às duas)
VCN 2 ──┘

1. Criar um único DRG
2. Ligar (attach) o DRG às duas VCNs
3. Route tables nos dois lados:

| Route table da | Destino | Target |
|---|---|---|
| VCN 1 | 192.168.0.0/16 | DRG |
| VCN 2 | 10.0.0.0/16 | DRG |

4. Security rules

**Sem peering?** As VCNs só conseguem conversar pela internet: Internet Gateway + IP público nas instâncias.

**O gateway da VCN vizinha não serve para você**
- Se a VCN 2 tiver um Internet Gateway, as instâncias da VCN 1 não podem usar esse IGW para sair para a internet, mesmo com as VCNs pareadas.
- O peering liga as duas VCNs entre si. Ele não transforma uma VCN em "caminho de passagem" para os gateways da outra. É a mesma regra do NAT Gateway da aula 5.14, que também não serve VCNs pareadas.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que o "checklist" do peering é o mesmo raciocínio de tudo que você estudou no módulo 5:
1. Caminho (LPG ou DRG) → como o gateway
2. Rota (route table) → como o 0.0.0.0/0 → IGW
3. Permissão (security list/NSG) → como liberar a porta 80

Rede na nuvem é sempre essa trinca: caminho + rota + permissão. Quando algo não funcionar, confira as três, nos dois lados.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- CIDRs sem sobreposição são obrigatórios. Essa é a primeira condição de qualquer peering.
- LPG → 2 LPGs (um por VCN) + conexão entre eles.
- DRG → 1 único DRG ligado às duas VCNs.
- Route rules nos DOIS lados. Se esquecer de um, o tráfego vai, mas a resposta não volta.
- Security rules também precisam liberar o tráfego. Peering + rota sem regra de segurança = bloqueado.
- Instâncias de uma VCN não podem usar o IGW (nem o NAT) da VCN pareada para sair para a internet.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é o pré-requisito para parear duas VCNs?
2. Quantos LPGs são necessários para parear duas VCNs? E quantos DRGs?
3. Escreva a regra de rota da VCN 1 (10.0.0.0/16) para alcançar a VCN 2 (192.168.0.0/16) usando DRG.
4. O que acontece se você configurar a rota só na VCN 1?
5. A VCN 1 está pareada com a VCN 2, que tem um Internet Gateway. As instâncias da VCN 1 podem sair para a internet por ele?
## Referências
- Documentação oficial da OCI: link da página relacionada
