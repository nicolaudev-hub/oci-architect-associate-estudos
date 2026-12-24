# Módulo 07 · Aula 18 — FastConnect Overview - Parte 1

> 📅 Data: 2026-12-22 · ⏱️ Duração: 16 min

## Resumo em 3 linhas
O FastConnect é uma conexão privada e dedicada entre a rede on-premises e a OCI, sem passar pela internet. Por isso oferece banda maior e uma experiência de rede mais confiável e consistente do que a VPN. A aula apresenta o vocabulário do FastConnect, e o ponto central é este: existe uma camada física (o cabo, chamado cross-connect) e uma camada lógica (o caminho isolado, chamado virtual circuit).

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Os locais**

| Termo | O que é |
|---|---|
| FastConnect | Conexão física, privada e dedicada entre a OCI e a rede on-premises |
| FastConnect location | Um data center onde você pode se conectar à OCI |
| Metro area | Uma área geográfica com várias FastConnect locations |
| Colocation | O seu equipamento também fica instalado dentro da FastConnect location (você tem a sua "gaiola", ao lado da gaiola da Oracle) |

**Quem leva a conexão até a Oracle**

| Termo | O que é |
|---|---|
| Oracle partner | Provedor de rede já integrado com a Oracle numa FastConnect location |
| Third-party provider | Provedor de rede que não está na lista de parceiros da Oracle |

Os dois são provedores de serviços de rede. A diferença é que o partner já tem a conexão física pronta com a Oracle.

**Físico × lógico (o ponto mais importante)**

| Camada | Nome | O que é |
|---|---|---|
| Física | Cross-connect | O cabo físico que liga a sua rede à Oracle na FastConnect location |
| Física | Cross-connect group | Um conjunto de cross-connects, usado quando você precisa de mais banda |
| Lógica | Virtual circuit | Um caminho de rede isolado, que roda por cima da conexão física |

**Os dois tipos de virtual circuit**

| Tipo | Conecta o on-premises a | Precisa de DRG? |
|---|---|---|
| Privado (private peering) | As suas VCNs | ✅ Sim |
| Público (public peering) | Os serviços públicos da OCI (como o Object Storage) | ❌ Não |

**Do lado da Oracle (dentro da gaiola, na FastConnect location)**
- Oracle edge = a borda da rede da Oracle, com dois equipamentos:
  - Physical device → termina a conexão física (o cross-connect)
  - Logical device → termina a conexão lógica (o virtual circuit)

**Protocolos**

| Termo | O que faz |
|---|---|
| Sessão BGP | A troca de informações de rota entre dois ASs (aula 7.8) |
| BFD (Bidirectional Forwarding Detection) | Só verifica se a conexão entre os equipamentos está de pé e detecta falhas rapidamente. Não troca rotas. |

**LOA (Letter of Authorization)**
Um documento que a Oracle emite autorizando outra pessoa a fazer a conexão física dentro da FastConnect location.

| Modelo de conexão | Precisa de LOA? | A LOA vai para |
|---|---|---|
| Oracle partner | ❌ Não, a conexão física já existe | — |
| Third-party provider | ✅ Sim | O provedor terceiro, que instala a conexão física |
| Colocation | ✅ Sim | O técnico do data center da FastConnect location |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Uma analogia que ajuda a guardar físico × lógico: o cross-connect é a estrada, e os virtual circuits são as faixas pintadas nela. Na mesma estrada (uma conexão física), você pode ter uma faixa para as suas VCNs (privada) e outra para os serviços públicos da Oracle (pública), cada uma isolada.

E lembre da aula 7.11: na prioridade de rotas do DRG, o virtual circuit (FastConnect) vem antes do IPSec (VPN). Faz sentido, porque o FastConnect é o caminho dedicado.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- FastConnect = privado, dedicado, mais banda, mais confiável e consistente.
- Físico = cross-connect (o cabo). Lógico = virtual circuit.
- Cross-connect group = vários cross-connects, para mais banda.
- Virtual circuit privado → VCNs, e precisa de DRG. Público → serviços públicos da OCI, e não usa DRG.
- BFD detecta falha de conexão. BGP troca rotas. Não confunda.
- LOA só para third-party provider e colocation, nunca para Oracle partner.
- Physical device termina o cross-connect. Logical device termina o virtual circuit.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre um Oracle partner e um third-party provider?
2. O que é o cross-connect? E o virtual circuit? Qual é físico e qual é lógico?
3. Qual é a diferença entre um virtual circuit privado e um público? Qual deles precisa de DRG?
4. Qual é a diferença entre BGP e BFD?
5. Em quais modelos de conexão a LOA é necessária, e para quem ela é entregue em cada caso?
## Referências
- Documentação oficial da OCI: link da página relacionada
