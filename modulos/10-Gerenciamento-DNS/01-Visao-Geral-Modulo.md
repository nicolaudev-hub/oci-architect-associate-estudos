# Módulo 10 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-28 · ⏱️ Duração: 1 min

## Resumo em 3 linhas
O módulo 10 trata do DNS na OCI: primeiro os componentes do serviço (servidores de nomes, zonas e a delegação de DNS), depois os dois tipos de zona da OCI (pública e privada), com demos de cada uma, e por fim as políticas de traffic management (como o failover), que usam o DNS para decidir para onde mandar os usuários.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  | Tema | O que é |
|---|---|
| Servidores de nomes (name servers) | Os servidores que respondem às consultas de DNS |
| Autoritativo × não autoritativo (recursivo) | O que tem a resposta "oficial" de um domínio × o que sai perguntando até encontrar a resposta |
| Delegação de DNS | Como a responsabilidade por um domínio é passada de um servidor para outro |
| Zonas públicas e privadas | Os dois tipos de zona de DNS da OCI |
| Traffic management | Políticas de direcionamento (steering), como o failover, para escolher o destino de cada usuário |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o que já vi
- O DNS já apareceu nas DHCP options padrão da VCN, que apontam para o "Internet and VCN Resolver" (aula 5.7).
- O DNS label e os DNS hostnames aparecem na criação da VCN e das subnets (aulas 5.7 e 5.21).
- No lab: o domínio do GPS (próprio ou DuckDNS) e o nome do Tailscale (vnic-davizao.tail1d1878.ts.net) são exemplos reais de DNS que você já usa.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->

## Referências
- Documentação oficial da OCI: link da página relacionada
