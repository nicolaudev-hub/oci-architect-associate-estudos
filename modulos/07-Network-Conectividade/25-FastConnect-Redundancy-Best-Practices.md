# Módulo 07 · Aula 25 — FastConnect: boas práticas de redundância

> 📅 Data: 2026-12-23 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
A redundância do FastConnect é uma responsabilidade dividida: a Oracle cuida de uma parte (os seus roteadores e, no caso de partner, a ligação partner ↔ Oracle) e o cliente cuida da outra (a ligação da própria rede). A regra geral é não ter ponto único de falha: dois caminhos físicos, de preferência em locais ou roteadores diferentes, e a VPN como backup.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que a Oracle já oferece**
- Vários partners em cada região
- Várias conexões físicas entre cada partner e a Oracle
- Pelo menos 1 FastConnect location por região (algumas têm mais)
- Pelo menos 2 roteadores FastConnect em cada location

**Onde colocar o segundo cross-connect**
1. ✅ Melhor: numa outra FastConnect location (sobrevive à queda de uma location inteira)
2. ✅ Se só houver uma location: num outro roteador de borda (edge) da mesma location

**Quem cuida do quê**

| Modelo | A Oracle cuida de | O cliente cuida de |
|---|---|---|
| Oracle partner | A redundância da ligação física entre o partner e a Oracle e dos roteadores na FastConnect location | A redundância da ligação entre a rede dele e a rede do partner |
| FastConnect Direct (third-party ou colocation) | A redundância dos roteadores na FastConnect location | A redundância da conexão física entre a rede dele e a Oracle |

**Partner: camada 2 × camada 3**

| | Camada 2 (layer 2) | Camada 3 (layer 3) |
|---|---|---|
| A sessão BGP é entre | O edge do cliente e a Oracle | O edge do cliente e o partner |
| Virtual circuits | 2, cada um num roteador físico diferente da Oracle | 1 só, já redundante e diverso automaticamente (o partner tem sessões BGP redundantes com a Oracle) |
| O cliente garante | Os 2 virtual circuits em caminhos diferentes | Que a ligação cliente ↔ partner seja redundante e diversa |

**FastConnect Direct:** 2 virtual circuits, cada um numa conexão física diferente (e em roteadores de borda diferentes).

**VPN como backup do FastConnect**
- FastConnect (peering privado) como link principal + pelo menos 1 túnel IPSec disponível como backup
- Dá para usar ECMP entre vários túneis para ter mais banda na VPN
- Se as mesmas rotas, com os mesmos atributos, forem anunciadas pelos dois caminhos, o FastConnect é o preferido (lembra da prioridade E-V-C-I-R da aula 7.11: o virtual circuit vem antes do IPSec)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
"Não ter ponto único de falha" (no single point of failure) é o princípio por trás de quase tudo em infraestrutura, não só em rede. No seu lab, você aplica a mesma ideia quando pensa em backup no Object Storage (os dados não ficam só na VM) ou em monitoramento numa VM separada da que é monitorada (o Grafana na E2, e não na A1). Numa entrevista, se perguntarem sobre alta disponibilidade, comece por aí: "onde está o ponto único de falha, e como eu o elimino?"

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Pelo menos 2 roteadores FastConnect por location e pelo menos 1 location por região.
- Segundo cross-connect: outra location (o ideal) ou outro roteador de borda.
- Partner: a Oracle cuida da ligação partner ↔ Oracle. O cliente cuida da ligação cliente ↔ partner.
- Direct: a Oracle cuida dos roteadores. O cliente cuida da conexão física.
- Partner camada 2 → BGP com a Oracle, 2 virtual circuits. Camada 3 → BGP com o partner, 1 virtual circuit já redundante.
- VPN = backup clássico do FastConnect. O FastConnect é preferido quando as rotas são iguais.
- ECMP para somar a banda de vários túneis.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde é melhor colocar um segundo cross-connect? E se a região tiver só uma FastConnect location?
2. No modelo com partner, o que a Oracle garante e o que fica a cargo do cliente?
3. Qual é a diferença entre os modelos de partner de camada 2 e camada 3? Quantos virtual circuits cada um precisa para ter redundância?
4. No FastConnect Direct, como os virtual circuits devem ser distribuídos?
5. Se as mesmas rotas forem anunciadas pelo FastConnect e pela VPN, qual caminho é preferido? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada
