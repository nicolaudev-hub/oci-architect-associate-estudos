# Módulo 07 · Aula 23 — FastConnect Colocation com a Oracle

> 📅 Data: 2026-12-23 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
No colocation, você já tem a sua gaiola e o seu equipamento (CPE) dentro da FastConnect location. Basta ligar o seu equipamento ao edge da Oracle com um cross-connect redundante, instalado pelo provedor do data center a partir da LOA. O passo a passo é praticamente o mesmo do third-party, mas quem recebe a LOA e faz o cabeamento é o data center, e não uma operadora.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **A arquitetura**

    [FastConnect location: gaiola do cliente (CPE) ══ cross-connect redundante ══ gaiola da Oracle (edge)] ── OCI

**Quando usar:** quando você já tem presença numa FastConnect location.

**O passo a passo**
1. Se for usar virtual circuit privado, criar um DRG
2. Criar a conexão: um cross-connect group ou um único cross-connect
3. Enviar a LOA na FastConnect location e pedir o cabeamento de cada cross-connect
4. Conferir que os níveis de luz da fibra estão bons e as interfaces estão "up"
5. Ativar cada cross-connect quando a fibra estiver pronta
6. Criar um ou mais virtual circuits
7. Configurar os roteadores de borda com as informações de BGP do virtual circuit
8. Pingar o IP BGP da Oracle e confirmar a sessão BGP
9. Testar a conexão

**Os três modelos, lado a lado**

| | Oracle partner | Third-party provider | Colocation |
|---|---|---|---|
| Quem faz a conexão física | Já existe (o partner) | A operadora | O provedor do data center |
| Criar cross-connects na OCI | ❌ | ✅ | ✅ |
| LOA | ❌ | ✅ para a operadora | ✅ para o data center |
| Ativar os cross-connects | ❌ | ✅ | ✅ |
| Quando usar | Na maioria dos casos (mais barato e flexível) | Já tem operadora ou não há partner | Já está na FastConnect location |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Uma forma rápida de não confundir os modelos na prova é perguntar "quem passa o cabo até a Oracle?":
- Ninguém, porque já está passado → partner
- Uma operadora contratada → third-party
- O técnico do data center onde eu já estou → colocation

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Colocation = o seu equipamento já está na FastConnect location.
- A LOA vai para o provedor do data center, que instala o cross-connect direto entre as gaiolas.
- O cross-connect é redundante.
- A conexão pode ser um cross-connect group ou um único cross-connect.
- Mesma sequência do third-party: cross-connects → LOA → cabeamento → luz/interfaces → ativar → virtual circuits → BGP → teste.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Em que situação o colocation é o modelo indicado?
2. Para quem você entrega a LOA no colocation?
3. A conexão no colocation precisa ter um cross-connect group ou pode ter um único cross-connect?
4. Qual é a principal diferença entre o colocation e o third-party provider?
5. Monte a tabela comparativa dos três modelos de cabeça: quem faz a conexão física e quem recebe a LOA.
## Referências
- Documentação oficial da OCI: link da página relacionada
