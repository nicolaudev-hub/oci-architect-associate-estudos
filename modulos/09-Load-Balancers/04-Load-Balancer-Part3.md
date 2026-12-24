# Módulo 09 · Aula 04 — Load Balancer - Parte 3

> 📅 Data: 2026-12-24 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
A parte 3 revisa o Load Balancer em slides. As novidades são poucas, mas importantes para a prova: o LB da OCI trabalha nas camadas 4 e 7, o shape dinâmico antigo não pode mais ser criado (só o flexível) e o roteamento por host permite balancear vários sites com um único LB.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Camadas suportadas pelo Load Balancer**

| Camada | Protocolos |
|---|---|
| 4 | TCP |
| 7 | HTTP, HTTPS, HTTP/2 |

**Shape: só flexível**
- Antes existia o shape dinâmico, que hoje não pode mais ser criado
- Agora só existe o shape flexível: mínimo + máximo de banda, de 10 a 8.000 Mbps
- Mínimo = prontidão para a carga. Máximo = controle de custo

**Recursos avançados (revisão)**
- Persistência de sessão (sticky sessions)
- Roteamento por caminho (path-based)
- Roteamento por host (host-based), também chamado de content-based
- Os 3 modos de SSL: termination, point-to-point e tunneling

**Roteamento por host = vários sites num único LB**
- host1.domain1.com → backend set 1
- host2.domain2.com → backend set 2
- O exemplo da aula: o LB fica numa subnet pública, com os dois backend sets atrás dele

**Roteamento por caminho = melhor uso dos recursos**
- /app → backend set 1
- /outro-caminho → backend set 2
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O host-based routing é útil para o seu lab no futuro: com um único ponto de entrada, dá para servir vários projetos em subdomínios diferentes (por exemplo, gps.seudominio e grafana.seudominio), cada um indo para o backend certo. O Caddy faz exatamente isso, numa escala menor. Na OCI, o equivalente seria um único Load Balancer com dois backend sets.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O Load Balancer da OCI suporta as camadas 4 (TCP) e 7 (HTTP, HTTPS, HTTP/2).
- Shape dinâmico não pode mais ser criado. Só o flexível (10 a 8.000 Mbps).
- Host-based routing também é chamado de content-based routing, e permite vários sites atrás de um único LB.
- Path-based routing otimiza o uso dos recursos.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais camadas e protocolos o Load Balancer da OCI suporta?
2. Ainda é possível criar um Load Balancer com shape dinâmico?
3. Qual é o outro nome do roteamento por host? Qual é a vantagem dele?
4. Como você serviria dois sites com domínios diferentes usando um único Load Balancer?
## Referências
- Documentação oficial da OCI: link da página relacionada
