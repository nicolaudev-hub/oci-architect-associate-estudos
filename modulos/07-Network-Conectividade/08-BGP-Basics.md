# Módulo 07 · Aula 08 — Noções básicas do BGP

> 📅 Data: 2026-12-22 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
O BGP (Border Gateway Protocol) é o protocolo de roteamento da internet: ele descobre os caminhos possíveis entre as redes e escolhe o melhor para cada destino. Para a OCI, ele importa porque o FastConnect sempre usa BGP, e a VPN Site-to-Site pode usar.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O vocabulário do BGP**

| Termo | O que é |
|---|---|
| BGP | O protocolo que escolhe as melhores rotas entre redes na internet |
| AS (Autonomous System) | Um conjunto de redes IP conectadas, sob o controle de uma única entidade administrativa (um provedor, uma nuvem, uma empresa) |
| ASN | O número que identifica cada AS (ex.: 31898 = Oracle, aula 6.7) |
| BGP peer | O equipamento na borda do AS que troca informações de rota com os peers vizinhos |

**O que o BGP faz**
1. Descoberta de rotas: os BGP peers trocam entre si quais redes cada um alcança
2. Seleção de caminho: entre os caminhos possíveis, escolhe o melhor

**Analogia:** é como um aplicativo de mapas, que olha todos os caminhos possíveis e mostra o melhor trajeto.

**O exemplo da aula: do AS 1 ao AS 3**

| Caminho | Saltos |
|---|---|
| AS 1 → AS 2 → AS 3 | 2 saltos ✅ escolhido |
| AS 1 → AS 6 → AS 5 → AS 4 → AS 3 | 4 saltos |

No exemplo, o BGP escolhe o caminho com menos saltos entre ASs. No mundo real ele considera outros critérios também, mas esse é o princípio básico cobrado.

**BGP na OCI**

| Conexão com o on-premises | Roteamento |
|---|---|
| VPN Site-to-Site | BGP, rotas estáticas ou os dois |
| FastConnect | Sempre BGP |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Este conceito fecha o círculo do módulo 6: o BYOIP e o BYOASN servem justamente para a OCI anunciar os IPs da empresa via BGP. Agora você sabe o que "anunciar" significa: o BGP espalha para as outras redes a informação "esses IPs são alcançáveis por este AS".

Para entrevista: "rota estática ou BGP?" → estática é simples, mas manual, e não se adapta se um link cair. O BGP é dinâmico, e redireciona o tráfego sozinho quando um caminho falha. Por isso o FastConnect, que é usado em ambientes críticos, sempre usa BGP.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- BGP = protocolo de roteamento da internet, que faz descoberta de rotas e seleção de caminho.
- AS = redes sob uma única administração. ASN = o número dele.
- BGP peer = o equipamento na borda do AS, que troca rotas com os vizinhos.
- No exemplo da prova, vence o caminho com menos saltos de AS.
- FastConnect → sempre BGP.
- VPN Site-to-Site → BGP, estático ou combinação.
- O ASN da Oracle é 31898 (aula 6.7). Ele aparece na configuração de BGP do FastConnect e da VPN.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é o BGP, e quais são as duas funções principais dele?
2. Qual é a diferença entre AS, ASN e BGP peer?
3. No exemplo da aula, por que o BGP escolheu o caminho AS 1 → AS 2 → AS 3?
4. A VPN Site-to-Site sempre usa BGP? E o FastConnect?
5. Qual é a vantagem do BGP sobre rotas estáticas?
## Referências
- Documentação oficial da OCI: link da página relacionada
