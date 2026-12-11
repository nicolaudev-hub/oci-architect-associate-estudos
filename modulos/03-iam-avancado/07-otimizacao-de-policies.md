# Módulo XX · Aula YY — IAM Policy Optimization-Part01

> 📅 Data: 2026-12-11 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
Com o tempo, policies se acumulam: duplicadas, redundantes, espalhadas. Otimizar é eliminar o que sobra e consolidar o que dá para juntar. E, para fazer isso direito, é preciso entender a regra mais importante desta aula: na OCI, a permissão mais ampla sempre vence.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Por que otimizar

Motivo	Explicação
Desempenho	Policies demais podem deixar as chamadas de API mais lentas
Limites	A OCI tem limite de policies e de statements. Bater no limite trava o crescimento do ambiente
Gestão e auditoria	Menos policies = mais fácil de revisar, auditar e atualizar

Analogia da aula: várias chaves para a mesma fechadura complicam o controle e abrem brechas.

2. Os 4 tipos de redundância

#	Situação	Por que é redundante	Solução
1	Duplicata exata no mesmo compartment	Duas equipes criaram a mesma regra sem saber uma da outra	Apagar a cópia, definir donos das policies e criar um processo de revisão
2	Mesma permissão no pai e no filho	O filho já herda do pai (aula 3.1)	Apagar a do filho
3	manage no pai e use no filho	manage já inclui use, read e inspect	Apagar a do filho
4	manage no pai e uma policy restritiva ou com condição no filho	A restrição no filho não tira o que o pai já deu	Apagar a do filho (ela não restringe nada)

3. A regra de ouro: a permissão mais ampla vence
Quando várias policies se aplicam, vale a que concede mais, não importa onde estejam na hierarquia. Depois que uma policy concede algo, nenhuma condição em outra policy consegue tirar.

Exemplo da aula: no compartment A, o grupo tem manage virtual-network-family. No B (filho), alguém escreve uma policy exigindo MFA para mexer nas VCNs. Não adianta: mesmo sem MFA, o grupo continua podendo tudo no B, porque já ganhou isso no A.

4. Consolidando policies com condições

Cenário: NetworkAdmin-B gerencia a rede no compartment B, e NetworkAdmin-C no C (ambos filhos de A).

4a. Se os dois grupos têm os mesmos membros: junte num statement só, vinculado no A, mas com condição. Sem ela, os grupos ganhariam acesso ao próprio A também:

Allow group NetworkAdmin-B, NetworkAdmin-C to manage virtual-network-family in compartment A
  where any {target.compartment.name = 'B', target.compartment.name = 'C'}

4b. Se os membros são diferentes: ainda dá para juntar, casando cada grupo com o seu compartment:

Allow group NetworkAdmin-B, NetworkAdmin-C to manage virtual-network-family in compartment A
  where any {
    all {target.compartment.name = 'B', request.groups.id = '<OCID do NetworkAdmin-B>'},
    all {target.compartment.name = 'C', request.groups.id = '<OCID do NetworkAdmin-C>'}
  }
any por fora (OU): vale se um dos pares for verdadeiro.
all por dentro (E): compartment e grupo precisam bater juntos.
Resultado: um membro do B tentando mexer no C é barrado.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Você já viu essa regra funcionando na rede! Lembra da auditoria de firewall, quando vimos que as regras da Security List e do NSG formam uma união? Bastava uma delas liberar a porta para o tráfego passar, e uma regra "mais restrita" na outra não bloqueava nada. As policies da OCI seguem a mesma lógica de união: o que uma libera, outra não tira. Por isso, nos dois casos, a forma de restringir é remover a regra que libera.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
A permissão mais ampla vence. Uma policy restritiva ou com condição não reduz o que outra policy já concedeu. Para restringir, é preciso mexer na policy que concede, não criar outra.
Verbs maiores incluem os menores: manage ⊃ use ⊃ read ⊃ inspect.
Herança + redundância: permissão igual ou menor no filho, já coberta pelo pai, é redundante.
Consolidar no pai exige condição, senão a permissão "vaza" para o próprio pai.
any de all: o padrão para "cada grupo só no seu compartment" numa policy única.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Cite três motivos para otimizar policies.
O grupo tem manage virtual-network-family no compartment A, e alguém criou use virtual-network-family no B (filho). O que fazer, e por quê?
No compartment B, uma policy exige MFA para o grupo mexer nas VCNs, mas o grupo já tem manage no A. A exigência de MFA funciona? Por quê?
Ao consolidar as policies de B e C numa só, vinculada no A, por que é preciso adicionar uma condição?
Na consolidação com membros diferentes, por que se usa any por fora e all por dentro?
Qual é a semelhança entre essa regra das policies e o comportamento de Security Lists + NSGs?
## Referências
- Documentação oficial da OCI: link da página relacionada

Part 2

Ideia central

A parte 1 tirou o que sobrava. A parte 2 junta o que dá para juntar e corta o excesso dos verbs: várias policies do mesmo grupo viram um statement só, e, em vez de verbs (que trazem pacotes prontos), você lista só as permissões necessárias. Menos statements e menos privilégio ao mesmo tempo.

🔑 Conceitos-chave

1. Cenário: lançar uma VM no compartment A (a VCN já existe; você está no grupo X)

São necessárias três policies "normais":

Allow group X to use subnets in compartment A            → SUBNET_READ, SUBNET_ATTACH, SUBNET_DETACH
Allow group X to manage instances in compartment A       → INSTANCE_CREATE, INSTANCE_DELETE, e muito mais
Allow group X to read app-catalog-listing in compartment A  → ver as imagens do catálogo

Problema: mesmo grupo, mesmo compartment, três statements, e os verbs dão mais do que o necessário. O manage instances inclui, por exemplo, excluir instâncias.

2. Otimização 1: listar permissões no lugar de verbs
A OCI aceita uma lista de permissões entre chaves, no lugar de <verb> <resource-type>:

Allow group X to {SUBNET_READ, SUBNET_ATTACH, INSTANCE_CREATE, INSTANCE_INSPECT} in compartment A
Um único statement cobre vários tipos de recurso (subnets e instâncias).
Só entra o que o caso de uso precisa: tirou-se o INSTANCE_DELETE, o SUBNET_DETACH...

3. Otimização 2: vários grupos, mesma permissão

Allow group X, Y to manage instances in compartment A

E, de novo, dá para trocar o manage pela lista exata: {INSTANCE_CREATE, INSTANCE_UPDATE, INSTANCE_DELETE, INSTANCE_INSPECT}.

4. Otimização 3: padrões (patterns) no nome
Com uma convenção de nomes, uma policy cobre vários compartments:

Allow group DevOps to manage instance-family in tenancy
  where target.compartment.name = /ProjectX*/

O /ProjectX*/ casa com ProjectX-Prod, ProjectX-Dev, ProjectX-QA... Duas policies (prod e dev) viram uma.

# Pontos de atenção 
Lista de permissões entre { } substitui verb + resource-type. Permite misturar tipos de recurso num statement e dá o menor privilégio mais preciso.
Verbs trazem pacotes prontos, às vezes com mais do que o necessário. A lista explícita entrega só o que foi pedido.
Vários grupos no mesmo statement: group X, Y.
Pattern /Nome*/ depende de uma convenção de nomes bem seguida. Se alguém criar um compartment fora do padrão, ele fica de fora; e se alguém criar um dentro do padrão sem querer, ele ganha o acesso.
O lado ruim da lista explícita (a aula não fala, mas importa): você precisa saber o nome exato de cada permissão, e se faltar uma, a operação falha com erro de autorização. Verbs são mais fáceis de manter, e listas são mais seguras. O equilíbrio depende do risco do recurso.

# Resumo das duas partes:

Parte 1: remover	Parte 2: juntar e afinar
Duplicatas exatas	Vários recursos num statement com { }
Redundância por herança	Vários grupos num statement
Verb menor já coberto por um maior	Lista de permissões no lugar do verb
Restrição que não restringe (a mais ampla vence)	Patterns para vários compartments

# Na pratica

É o formato ideal para o usuário do Terraform. Quando chegarmos lá, em vez de manage virtual-network-family + manage instance-family, dá para começar pelos verbs, ver o que o Terraform realmente usa e depois trocar por uma lista explícita. Uma forma prática de descobrir o que ele usa é o Audit da OCI (aparece num módulo mais à frente), que registra cada chamada de API.

E o pattern combina com aquela convenção de nomes do lab: se os compartments forem lab-rede, lab-compute..., uma única policy com /lab-*/ cobre todos.

Perguntas de revisão
Qual é a vantagem de listar permissões ({SUBNET_ATTACH, INSTANCE_CREATE}) em vez de usar verbs?
Reescreva estas duas policies como um único statement: Allow group X to manage instances in compartment A e Allow group Y to manage instances in compartment A.
O que o pattern /ProjectX*/ faz numa condição?
Qual é o risco de usar patterns se a convenção de nomes não for respeitada?
Qual é a desvantagem de listar permissões explicitamente, em vez de usar verbs?