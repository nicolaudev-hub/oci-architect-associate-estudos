# Módulo 03 · Aula 2 — Conditional Policies

> 📅 Data: 2026-12-10 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
O where permite refinar uma policy com condições. A permissão só vale quando a condição é verdadeira. Isso dá um controle de acesso muito mais granular do que só "grupo + verb + recurso + compartment".

Allow <subject> to <verb> <resource-type> in <location> where <condição>

Cada condição é avaliada como True, False ou Not Applicable (quando a variável não faz sentido para aquela requisição).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| As duas variáveis: request e target

Variável	Sobre o quê	Exemplos
request.	A requisição: quem pede, de onde, que operação	request.user.id, request.permission, request.region
target.	O recurso alvo da requisição	target.bucket.name, target.compartment.id

Para gravar: request = quem está pedindo, target = o que está sendo pedido.

2. Exemplos da aula

# Só um usuário específico
... where request.user.id = 'ocid1.user.oc1..xxxx'

# "manage" amplo, mas reduzido a só duas permissões
... where any {request.permission = 'OBJECT_INSPECT', request.permission = 'OBJECT_CREATE'}

# Só um bucket específico
... where target.bucket.name = 'BucketA'

3. Condição simples x múltipla

Tipo	Operadores / palavras-chave	Lógica
Simples	= (igual) ou != (diferente)	Retorna True ou False
Múltipla: any { }	Pelo menos uma é verdadeira	OU (OR)
Múltipla: all { }	Todas precisam ser verdadeiras	E (AND)

4. Os valores

Strings entre aspas simples: 'ocid1.user...', 'nome@empresa.com'.
Padrões (pattern matching) com curinga: /HR*/ casa com tudo que começa com "HR".

5. Os três casos práticos

# Restringir a uma região (compartments são globais!)
Allow group PhoenixAdmins to manage all-resources in tenancy where request.region = 'phx'

# Tenancy inteira, EXCETO um compartment
Allow group NetworkAdmins to manage virtual-network-family in tenancy
  where target.compartment.id != 'ocid1.compartment.oc1..xxxx'

# Só alguns tipos de Autonomous Database
Allow group ADBAdmins to manage autonomous-databases in tenancy
  where any {target.workloadType = 'OLTP', target.workloadType = 'DW', target.workloadType = 'AJD'}  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
Allow <subject> to <verb> <resource-type> in <location> where <condição>

Cada condição é avaliada como True, False ou Not Applicable (quando a variável não faz sentido para aquela requisição).
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Restringir à sua região: o usuário do Terraform poderia ter where request.region = ... com a sua região (sa-vinhedo-1). Se um erro no código apontasse para outra região, a OCI recusaria. Confira na documentação o código curto da região de Vinhedo, porque a condição costuma usar o código (como phx para Phoenix).
Mais uma camada de proteção para a conta PAYG, somando com a quota (aula 2.9): quota limita quanto, condição limita onde
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
any = OU, all = E. É a troca mais provável de cair.
request x target: atributo de quem pede ou de onde vem → request; atributo do recurso → target.
Strings vão entre aspas simples.
Não existe deny, mas o != "simula" uma exceção: "pode tudo na tenancy, menos naquele compartment". Isso conversa com a regra da aula 2.7: em vez de negar, você concede com uma condição que exclui o que não quer.
Por que restringir região faz sentido: compartments são globais (aula 2.8). Sem condição, quem tem acesso a um compartment pode criar recursos em qualquer região assinada.
Not Applicable: quando a variável não se aplica à requisição (ex.: target.bucket.name numa operação que não envolve um bucket específico), a condição não concede o acesso. É um dos motivos de policies com condição darem comportamentos "estranhos": teste sempre.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a diferença entre as variáveis request e target? Dê um exemplo de cada.
Qual palavra-chave equivale a OU, e qual equivale a E?
Como dar a um grupo acesso à rede na tenancy inteira, exceto num compartment específico?
Por que pode ser útil limitar um grupo a uma região, se ele já está limitado a um compartment?
Escreva uma condição que libere só os buckets cujo nome começa com "logs".
## Referências
- Documentação oficial da OCI: link da página relacionada