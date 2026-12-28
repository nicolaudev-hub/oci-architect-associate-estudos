# Módulo 11 · Aula 02 — Network Command Center: visão geral

> 📅 Data: 2026-12-28 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O Network Command Center reúne num lugar só todas as ferramentas de rede da OCI para três tarefas: visualizar, monitorar e diagnosticar. A aula apresenta as 6 ferramentas, incluindo uma que não aparece na lista de aulas do módulo: os flow logs.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| | Ferramenta | O que faz |
|---|---|
| Network Visualizer | Mostra a topologia da rede virtual de forma interativa: os recursos, as ligações e as dependências entre eles |
| Network Path Analyzer | Encontra problemas de configuração analisando a conectividade configurada (rotas, regras de segurança...) |
| Flow logs | Registram informações do tráfego de rede, para monitoramento e segurança |
| Inter-region latency dashboard | Mostra a saúde e as métricas de rede entre todas as regiões |
| VTAP (Virtual Test Access Point) | Espelha todo o tráfego de entrada e saída de uma origem e envia a cópia para um destino, para troubleshooting, análise de segurança e monitoramento |
| Capture filter | Um conjunto de regras que define qual tráfego é capturado por um VTAP ou por um flow log |

**Três tipos de ferramenta**

| Tipo | Ferramentas |
|---|---|
| Olham a configuração | Network Visualizer, Network Path Analyzer |
| Olham o tráfego real | Flow logs, VTAP (com os capture filters) |
| Olham as métricas | Inter-region latency dashboard |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
A diferença entre "olhar a configuração" e "olhar o tráfego real" é importante na hora de diagnosticar:
- O Path Analyzer diz se o tráfego deveria passar, de acordo com as rotas e regras configuradas.
- O VTAP e os flow logs mostram o que está passando de verdade.

Se o Path Analyzer diz que o caminho está liberado, mas a conexão ainda falha, o problema provavelmente está fora da configuração da OCI. Lembra do firewall dentro da VM (o iptables ou o firewall-cmd das demos 5.25 e 5.27)? A OCI não enxerga esse firewall, então ele é o próximo suspeito.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Network Command Center = experiência unificada para visualizar, monitorar e diagnosticar a rede.
- Network Path Analyzer analisa a conectividade configurada, não os pacotes reais.
- VTAP espelha (copia) o tráfego de uma origem para um destino.
- Capture filter vale tanto para o VTAP quanto para os flow logs.
- Flow logs = informações do tráfego para monitoramento e segurança.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as três tarefas que o Network Command Center reúne?
2. Qual é a diferença entre o Network Path Analyzer e o VTAP?
3. Para que servem os flow logs?
4. Em quais ferramentas o capture filter é usado?
5. O Path Analyzer diz que o caminho está liberado, mas a conexão falha. Onde você procuraria o problema?
## Referências
- Documentação oficial da OCI: link da página relacionada
