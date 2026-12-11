# Módulo XX · Aula YY — Título da aula

> 📅 Data: 2026-12-11 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
Até agora, quem recebia permissão eram pessoas (usuários em grupos). Os dynamic groups fazem o mesmo para recursos: agrupam instâncias, bancos de dados, functions etc. para que eles possam chamar outros serviços da OCI com permissão própria, sem precisar de chave API guardada. O "dinâmico" vem de que os membros entram e saem sozinhos, por regras.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Revisão rápida de termos

Termo	Significado
Principal	A identidade de quem faz a chamada
User	Uma pessoa com acesso à OCI
Instance	Uma VM ou host dentro da tenancy
Service	Um serviço da OCI (Compute, Networking, IAM...)
Resource	Algo criado num serviço (banco, load balancer, VM...)

2. Os 3 tipos de resource principal (com as analogias da aula)

Tipo	Analogia	Ideia	Exemplo
Infrastructure principal	🪪 Certidão de nascimento	O próprio recurso, por existir na OCI, vira uma identidade	Instance principal: a VM chama o Object Storage
Stack principal	🛂 Passaporte (em cima da certidão)	Uma identidade projetada sobre outra: um serviço age por um recurso que ele controla	Um banco de dados gravando seus backups no Object Storage
Ephemeral principal	🎫 Crachá de visitante de um dia	Credencial temporária, injetada só para aquela execução	Functions acessando outro serviço por pouco tempo

3. Matching rules: como os membros entram
Você não adiciona membros na mão: escreve regras, e quem bate com elas vira membro automaticamente.

# Todas as instâncias de um compartment
ALL {instance.compartment.id = 'ocid1.compartment.oc1..xxxx'}

# Uma instância específica
instance.id = 'ocid1.instance.oc1..xxxx'

# Um tipo de recurso, num compartment
ALL {resource.type = '<tipo>', resource.compartment.id = 'ocid1.compartment.oc1..xxxx'}

Se você cria uma VM nesse compartment, ela entra no grupo; se exclui, ela sai. Sem manutenção manual.

4. A policy para o dynamic group

Allow dynamic-group Default/BackupInstancias to manage objects in tenancy
  where all {target.bucket.name = 'backups', request.region = '<regiao>'}

A palavra-chave é dynamic-group, e não group. E as condições das aulas anteriores (bucket, região) funcionam aqui também.

5. O fluxo

1. Criar o dynamic group  →  2. Definir as matching rules  →  3. Escrever a policy

⚠️ Sem policy, os membros não conseguem fazer nada. Entrar no grupo não dá permissão.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Esta aula é a resposta definitiva para aquela chave API de admin que encontramos na osrm-vnic e revogamos. Ela estava lá porque a VM precisava falar com a OCI, mas o jeito certo é:

❌ Antes (o que estava na VM)	✅ Com dynamic group
Chave API de admin guardada no disco	Nenhuma chave no disco
Se a VM fosse invadida, o atacante levava a tenancy inteira	Se a VM for invadida, o atacante só tem o que a policy libera
Acesso a tudo	Acesso só ao necessário
A chave precisa ser trocada manualmente	Credencial temporária, renovada automaticamente pela OCI

Aplicação concreta (para quando fizermos a 3ª cópia do mapa no Object Storage):

Dynamic group a1-backup com a regra instance.id = '<OCID da offgrid-server>'.
Policy só com OBJECT_CREATE + OBJECT_INSPECT no bucket de backup (a ideia de backup imutável da aula 3.3).
Na A1: oci os object put ... --auth instance_principal. Sem chave, sem ~/.oci/config.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Group = pessoas. Dynamic group = recursos. Qualquer questão com "uma instância precisa acessar o Object Storage / Vault" aponta para dynamic group + instance principal.
"Dinâmico" por causa das matching rules: os membros mudam sozinhos.
As 3 analogias: certidão (infraestrutura) → passaporte (stack) → crachá temporário (efêmero).
Na policy: Allow dynamic-group <domínio>/<nome> ....
Fluxo: criar → regra → policy. Sem policy, nada funciona, assim como nos grupos de usuários (aula 2.6).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a diferença entre um group e um dynamic group?
Por que o dynamic group se chama "dinâmico"?
Relacione as analogias aos tipos: certidão de nascimento, passaporte e crachá de um dia.
Escreva uma matching rule que inclua todas as instâncias de um compartment.
Você criou o dynamic group e as regras, mas a instância ainda não consegue acessar o bucket. O que está faltando?
Por que usar instance principal é mais seguro do que guardar uma chave API na VM?
## Referências
- Documentação oficial da OCI: link da página relacionada