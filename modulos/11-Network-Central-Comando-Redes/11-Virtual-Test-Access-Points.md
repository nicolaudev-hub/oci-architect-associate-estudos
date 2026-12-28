# Módulo 11 · Aula 11 — Virtual Test Access Points

> 📅 Data: 2026-12-28 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O VTAP (Virtual Test Access Point) faz uma cópia (espelhamento) do tráfego de um recurso e manda essa cópia para outro lugar, onde ela pode ser analisada: para troubleshooting, análise de segurança ou monitoramento. O tráfego original segue normalmente. A cópia viaja encapsulada em VXLAN (UDP 4789) até um Network Load Balancer, que a entrega às ferramentas de análise.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os 3 componentes**

| Componente | O que é |
|---|---|
| VTAP source | O recurso monitorado, cujo tráfego é espelhado |
| VTAP target | Quem recebe a cópia: sempre um Network Load Balancer |
| Capture filter | As regras que escolhem qual tráfego entra na cópia (aula 11.9) |

**Como funciona (o exemplo da aula)**

    VM (subnet A) ──tráfego normal──► VM (subnet B)
         │
         └─ VTAP: o tráfego corresponde ao capture filter → cópia em VXLAN (UDP 4789)
                     ↓
               NLB (subnet C) ──► backend set (ferramentas de análise)

**Quem pode ser a origem (source)**
- A VNIC de uma instância de computação
- Um Load Balancer
- Um DB system
- Um cluster de VMs Exadata
- Um Autonomous Database

**Regras do destino (target)**
- Precisa ser um Network Load Balancer
- Com um listener UDP na porta 4789
- Na mesma VCN da origem

**Regras gerais**
- A origem e o destino precisam estar na mesma VCN
- Se vários VTAPs tiverem origens que se sobrepõem, vale o da origem mais específica

**Casos de uso**
- Inspeção profunda de pacotes (DPI), para detectar comportamento anômalo
- Compliance: quando há exigência de registrar e monitorar o tráfego
- Troubleshooting de problemas de desempenho das aplicações

**Flow logs × VTAP**

| | Flow logs | VTAP |
|---|---|---|
| O que registra | Informações sobre o tráfego (quem falou com quem, porta, aceito ou rejeitado) | Uma cópia dos pacotes inteiros |
| Para onde vai | O serviço de Logging | Um NLB, e dele para as ferramentas de análise |
| Uso típico | Auditoria e monitoramento | Inspeção profunda do conteúdo |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Nos backends do NLB que recebe a cópia, normalmente rodam ferramentas de segurança como Suricata ou Zeek (sistemas de detecção de intrusão, os IDS), ou um analisador de pacotes como o Wireshark, que você talvez já conheça da trilha da Cisco. Montar algo assim é um projeto avançado de Blue Team, mas vale saber que é para isso que o VTAP existe: alimentar essas ferramentas sem precisar instalá-las em cada servidor.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- VTAP = espelhamento de tráfego: o original segue, e uma cópia vai para análise.
- 3 componentes: source, target e capture filter.
- Target = sempre um NLB, com listener UDP na porta 4789.
- O tráfego espelhado é encapsulado em VXLAN.
- Origem e destino na mesma VCN.
- Origens sobrepostas → vale a mais específica.
- Sources possíveis: VNIC de instância, LB, DB system, Exadata e Autonomous Database.
- Casos de uso: DPI, compliance e troubleshooting.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que o VTAP faz com o tráfego da origem? O tráfego original é afetado?
2. Quais são os 3 componentes de um VTAP?
3. Que recurso pode ser o destino de um VTAP, e com qual configuração?
4. Cite três recursos que podem ser a origem de um VTAP.
5. Qual é a diferença entre os flow logs e o VTAP?
## Referências
- Documentação oficial da OCI: link da página relacionada
