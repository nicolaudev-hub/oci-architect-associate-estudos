# Módulo 07 · Aula 15 — Site-to-Site VPN - Parte 2

> 📅 Data: 2026-12-22 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
A parte 2 revisa a VPN Site-to-Site em slides e acrescenta três coisas: a alta disponibilidade dos 2 túneis (cada um termina num roteador diferente da Oracle), os casos de uso e a lista de fabricantes de CPE verificados pela Oracle.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Alta disponibilidade:** os 2 túneis de cada conexão IPSec terminam em 2 roteadores redundantes da Oracle. Se um cair, o outro mantém a conexão.

**Casos de uso**

| Caso de uso | Por quê |
|---|---|
| POC (prova de conceito) | Sem contrato, sem compromisso e rápida de montar, sem linha dedicada |
| Ligar matriz, filiais e data centers à OCI | Todos os locais acessam as aplicações na nuvem |
| Conectar a infraestrutura existente ou outras nuvens | Multicloud e nuvem híbrida |
| Redundância para o FastConnect | A VPN como link de backup do FastConnect |

**Os papéis de cada lado**

| Lado | Equipamento | Papel |
|---|---|---|
| OCI | DRG (ligado à VCN) | O "VPN headend", a ponta da VPN do lado da Oracle |
| On-premises | CPE (hardware ou software) | O roteador VPN da empresa |

**CPEs verificados pela Oracle:** Cisco, Fortinet, Check Point, Juniper e Libreswan (software livre, para Linux)

**Para criar o objeto CPE:** basta um nome e o IP público do equipamento.

**Fluxo de criação:** objeto CPE → conexão IPSec (liga o CPE ao DRG) → 2 túneis criados automaticamente
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O Libreswan na lista de CPEs significa que uma VM Linux pode fazer o papel do "equipamento on-premises". Ou seja, dá para simular uma VPN Site-to-Site inteira só com VMs: uma VM com Libreswan fazendo papel de "data center" e a VCN do outro lado. É provavelmente o que as próximas demos vão mostrar. E é um lab ótimo de rede para o portfólio, se o custo ficar dentro do Free Tier.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- 2 túneis = 2 roteadores redundantes da Oracle = alta disponibilidade.
- VPN como backup do FastConnect é um caso de uso clássico (lembre da prioridade de rotas da aula 7.11: o virtual circuit vence o IPSec, então a VPN fica como reserva).
- DRG = VPN headend do lado da OCI.
- Objeto CPE = nome + IP público.
- Até 8 conexões IPSec por IP público de CPE (repetido da parte 1).
- Libreswan é um CPE de software, rodando em Linux.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que os 2 túneis garantem alta disponibilidade?
2. Cite três casos de uso da VPN Site-to-Site.
3. O que é o "VPN headend" do lado da OCI?
4. O que é preciso informar para criar um objeto CPE?
5. Cite dois fabricantes de CPE verificados pela Oracle. Qual deles é software?
## Referências
- Documentação oficial da OCI: link da página relacionada
