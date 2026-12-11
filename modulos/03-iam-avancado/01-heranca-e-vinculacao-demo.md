# Módulo 03 · Aula 1.2 — Demo herança e vinculação

> 📅 Data: 2026-12-10 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo prova, no console, a tabela da aula teórica: onde a policy fica muda a forma de escrever o caminho, e escolher o escopo errado pode dar mais acesso do que você queria.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Cenário: o usuário prodnetadmin01, do grupo ProdNet, precisa criar VCNs só no compartment C.

OCI-AA-Demos
└── A
    └── B
        └── C   ← o único lugar onde ele deve ter acesso

Teste 1: policy vinculada no C

Allow group ProdNet to manage virtual-network-family in compartment C

✅ Criada sem erro. O usuário consegue criar a VCN no C. Antes disso, no compartment de cima, ele não via nada.

Teste 2: a mesma policy, agora vinculada no A
❌ A criação da policy falha. Vinculada no A, ela só "enxerga" os filhos diretos (o B), e não sabe que o C existe.

As duas formas de consertar:

Opção	Policy	Resultado
❌ Ampliar o escopo	... in compartment A	Funciona, mas pela herança dá acesso a A, B e C. Mais do que o necessário
✅ Usar o caminho	... in compartment B:C	Fica guardada no A, mas dá acesso só ao C

Teste 3: a prova do menor privilégio
Com a policy B:C vinculada no A:

No C: continua vendo e gerenciando a VCN. ✅
No B e no A: sem permissão para listar nada. 🚫  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Caminho errado = a policy nem é criada. O erro aparece na hora de salvar a policy, não só quando o usuário tenta usar.
"Consertar" ampliando o escopo é a resposta errada em questão de menor privilégio. Se a pergunta diz "somente no compartment C" e a policy fica num compartment acima, a resposta certa usa o caminho (B:C), não o compartment de cima.
Herança só desce: acesso ao C não deu acesso ao B nem ao A, como o teste 3 mostrou.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Por que a policy in compartment C falhou quando foi vinculada no compartment A?
Mudar para in compartment A resolve o erro. Por que essa não é a melhor solução?
Com a policy in compartment B:C vinculada no A, o usuário consegue listar recursos no B? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada