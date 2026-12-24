# Módulo 07 · Aula 19 — FastConnect Overview - Parte 2

> 📅 Data: 2026-12-22 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
O FastConnect tem três modelos de conexão, que mudam conforme quem leva o cabo até a Oracle: um Oracle partner, um provedor terceiro (third-party provider) ou você mesmo, com equipamento instalado na FastConnect location (colocation). No console, o partner é uma opção própria, e os outros dois ficam juntos dentro de "FastConnect Direct".

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os três modelos no console**

    FastConnect
    ├── Oracle Partner
    └── FastConnect Direct
          ├── Third-party provider
          └── Colocation with Oracle

**Modelo 1: com um Oracle partner**

    Data center (CPE) ── rede do partner ── [FastConnect location: edge do partner ══ edge da Oracle] ── OCI

- A conexão entre o partner e a Oracle já existe na FastConnect location
- Você só contrata o partner para ligar o seu data center até a rede dele
- Não precisa de LOA

**Modelo 2: com um third-party provider**

    Data center (CPE) ── operadora de sua escolha ══ cross-connect ══ [edge da Oracle] ── OCI

- Você escolhe a operadora (que não é parceira da Oracle) e contrata um circuito privado e dedicado
- A operadora é responsável pela conexão física entre o seu data center e o edge da Oracle
- Precisa de LOA: a Oracle emite e você encaminha para a operadora, que faz o cross-connect

**Modelo 3: colocation com a Oracle**

    [FastConnect location: a sua gaiola (edge) ══ cross-connect de fibra ══ gaiola da Oracle] ── OCI

- Você já tem equipamento instalado na FastConnect location
- Precisa de LOA: a Oracle emite e você entrega ao provedor do data center, que instala o cross-connect de fibra entre a sua gaiola e a da Oracle

**Comparação rápida**

| | Oracle partner | Third-party provider | Colocation |
|---|---|---|---|
| No console | Oracle Partner | FastConnect Direct | FastConnect Direct |
| Quem faz a conexão física até a Oracle | Já existe (o partner) | A operadora que você escolheu | O provedor do data center |
| LOA | ❌ | ✅ para a operadora | ✅ para o data center |
| Você precisa de | Contratar o partner | Contratar uma operadora | Ter equipamento na FastConnect location |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Uma forma de lembrar os três modelos é pensar numa mudança de casa:
- Partner = contratar uma transportadora que já tem acordo com o prédio: é só agendar.
- Third-party = contratar uma transportadora qualquer: você precisa de uma autorização (a LOA) para ela entrar no prédio.
- Colocation = você já mora no prédio: só precisa de autorização para o zelador (o técnico do data center) passar o cabo até o vizinho.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- 3 modelos: Oracle partner, third-party provider e colocation.
- No console: "Oracle Partner" ou "FastConnect Direct" (que inclui o third-party e o colocation).
- Partner = sem LOA, porque a ligação com a Oracle já está pronta.
- Third-party = LOA entregue à operadora.
- Colocation = LOA entregue ao provedor do data center, e a ligação é um cross-connect de fibra entre as gaiolas.
- Se a questão disser "a empresa já tem equipamentos na FastConnect location", a resposta é colocation.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os três modelos de conexão do FastConnect?
2. No console, quais modelos ficam dentro de "FastConnect Direct"?
3. Por que o modelo com Oracle partner não precisa de LOA?
4. No modelo third-party, para quem você entrega a LOA? E no colocation?
5. Uma empresa já tem servidores numa FastConnect location. Qual modelo ela deve usar?
## Referências
- Documentação oficial da OCI: link da página relacionada
