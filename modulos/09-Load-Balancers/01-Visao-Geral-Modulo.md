# Módulo 09 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-24 · ⏱️ Duração: 1 min

## Resumo em 3 linhas
O módulo 9 trata da distribuição de tráfego na OCI. Existem dois tipos de balanceador: o Load Balancer e o Network Load Balancer, cada um com os seus casos de uso. O módulo também cobre as versões pública e privada, e termina com o Web Application Acceleration, que acelera o tráfego de camada 7.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  | Tema | O que é |
|---|---|
| Load Balancer | O balanceador "completo", que entende o tráfego da aplicação (camada 7, HTTP/HTTPS) |
| Network Load Balancer | O balanceador de rede (camada 4), mais simples e rápido |
| Público × privado | Se o balanceador recebe tráfego da internet ou só da rede interna |
| Web Application Acceleration | Acelera o tráfego de camada 7 que passa pelo Load Balancer, usando cache e compressão |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o que já vi
- O Load Balancer apareceu como recurso que aceita NSG (aula 5.23).
- O IP reservado num Load Balancer, para manter o mesmo IP mesmo recriando o LB, apareceu na demo de IP management (aula 6.9).
- Subnets públicas e privadas (módulo 5) vão definir onde cada tipo de LB fica.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->

## Referências
- Documentação oficial da OCI: link da página relacionada
