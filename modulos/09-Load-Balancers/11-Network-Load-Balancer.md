# Módulo 09 · Aula 11 — Network Load Balancer

> 📅 Data: 2026-12-24 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
O Network Load Balancer (NLB) trabalha no nível da conexão (camadas 3 e 4): ele não abre o tráfego para ver o HTTP, só olha IPs, portas e protocolo. Em troca, entrega vazão alta com latência baixíssima, escala sozinho (sem configurar banda) e preserva os IPs e portas de origem e destino. É a escolha para cargas sensíveis à latência e tráfego muito variável.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Características do NLB**
- Camadas 3 e 4: balanceia por conexão
- Preserva o IP e a porta de origem e de destino: o backend enxerga o IP real do cliente
- Vazão alta com latência ultrabaixa
- Feito para padrões de tráfego voláteis
- Não precisa configurar banda: é elástico, escala para cima e para baixo conforme o tráfego
- Ideal para cargas sensíveis à latência

**As 3 políticas de balanceamento (por hash)**

| Política | Campos usados no hash |
|---|---|
| 5-tuple (padrão) | IP de origem, porta de origem, IP de destino, porta de destino e protocolo |
| 3-tuple | IP de origem, IP de destino e protocolo |
| 2-tuple | IP de origem e IP de destino |

Quanto menos campos no hash, mais "grudado" o cliente fica no mesmo backend: com 2-tuple, o mesmo par de IPs vai sempre para o mesmo servidor, mesmo que a porta mude.

**Load Balancer × Network Load Balancer**

| | Load Balancer | Network Load Balancer |
|---|---|---|
| Camadas | 4 e 7 (TCP, HTTP, HTTPS, HTTP/2) | 3 e 4 |
| Enxerga | A aplicação (URL, host, cookies) | IPs, portas e protocolo |
| Recursos de camada 7 | Path/host routing, SSL, sticky sessions | ❌ |
| Banda | Shape flexível (10 a 8.000 Mbps) | Elástica, sem configurar |
| IP do cliente no backend | Não preserva por padrão | ✅ Preserva |
| Políticas | Round robin, least connections, IP hash | 5-tuple, 3-tuple, 2-tuple |
| Ponto forte | Inteligência na aplicação | Velocidade e latência baixíssima |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
A preservação do IP de origem tem uma vantagem prática: os logs do seu backend mostram o IP real de cada cliente. Com um LB de camada 7, o backend normalmente vê o IP do próprio LB, e o IP do cliente vem num cabeçalho HTTP (o X-Forwarded-For). Isso importa para logs, segurança (bloquear um IP abusivo) e estatísticas.

Vale conferir no seu tenancy: o NLB costuma ser um serviço sem cobrança na OCI, o que o torna interessante para praticar.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- NLB = camadas 3 e 4, no nível da conexão.
- Preserva IP e porta de origem e destino.
- Vazão alta, latência ultrabaixa, ideal para cargas sensíveis à latência e tráfego volátil.
- Sem configuração de banda: escala elasticamente.
- Política padrão: 5-tuple hash. As outras: 3-tuple e 2-tuple.
- Precisa de roteamento por URL, SSL ou sticky session por cookie? → Load Balancer. Precisa de velocidade máxima, de preservar o IP do cliente ou de protocolos que não são HTTP? → NLB.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Em quais camadas o NLB trabalha?
2. O que significa dizer que o NLB "preserva" os IPs e portas?
3. Por que não é preciso configurar banda no NLB?
4. Quais são as 3 políticas do NLB, e qual é a padrão? Que campos entram em cada uma?
5. Você precisa de roteamento por caminho de URL. LB ou NLB? E para uma aplicação de jogo online sensível à latência?
## Referências
- Documentação oficial da OCI: link da página relacionada
