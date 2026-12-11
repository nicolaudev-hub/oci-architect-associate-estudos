# Módulo 03 · Aula 4 — Tag-Based Access Control

> 📅 Data: 2026-12-10 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
Tags são metadados (pares chave = valor) que você coloca em recursos, grupos e compartments, como projeto = GPS ou ambiente = Prod. No controle de acesso por tags, a policy olha para a tag em vez de citar grupos ou compartments pelo nome. Resultado: uma única policy vale para vários grupos e compartments, e para dar ou tirar acesso basta mudar a tag, sem mexer na policy.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  Estrutura de uma tag (defined tag)

operation    .    project    =    'Prod'
└namespace┘      └─ chave ─┘      └valor┘

O namespace agrupa chaves relacionadas e deixa as tags mais organizadas.

2. Onde a tag pode estar: em quem pede ou no alvo

Tag em...	Variável	Exemplo de uso
Grupo de quem pede	request.principal.group.tag.<ns>.<chave>	Liberar para qualquer grupo marcado como "Admin"
Compartment de quem pede (dynamic group / instâncias)	request.principal.compartment.tag.<ns>.<chave>	Instâncias que estão num compartment marcado como "Prod"
Recurso alvo	target.resource.tag.<ns>.<chave>	Só mexer em recursos marcados como "Prod"
Compartment do recurso alvo	target.resource.compartment.tag.<ns>.<chave>	Só mexer em recursos de compartments marcados como "Test"

Mesma lógica da aula 3.2: request = quem pede, target = o que é pedido.

3. Caso 1: tag no grupo (vários admins acessando um compartment novo)

Os grupos A-Admin, B-Admin e C-Admin recebem a tag EmployeeGroup.Role = 'Admin'.
Surge o compartment Test, e os três grupos precisam de acesso total a ele.
Em vez de criar um grupo novo (e manter os membros sincronizados na mão):
Allow any-user to manage all-resources in compartment Test
  where request.principal.group.tag.EmployeeGroup.Role = 'Admin'
Qualquer grupo que receber essa tag no futuro ganha acesso, sem alterar a policy.

4. Caso 2: tag no compartment (testadores em vários projetos)

Os projetos A, B e C têm, cada um, um compartment test e um prod. Todos os test recebem a tag ResourceGroup.Role = 'Test'.
Allow group DomainA/Testers to use all-resources in tenancy
  where target.resource.compartment.tag.ResourceGroup.Role = 'Test'
Os Testers acessam todos os compartments de teste com uma linha só. Para revogar, é só trocar a tag.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Já é útil no seu lab, mesmo sem policies: tags como projeto = GPS e ambiente = Prod nas VMs servem também para custos (filtrar a fatura por projeto) e organização. Quando o Terraform entrar, ele pode aplicar essas tags automaticamente em tudo o que criar.
No Entra ID, a ideia lembra os grupos dinâmicos, em que a participação no grupo depende de um atributo (departamento, cargo) e não de adicionar pessoa por pessoa. Lá é atributo do usuário; aqui é tag em grupo, compartment ou recurso.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Vantagem principal: dar ou revogar acesso mudando tags, sem editar policies, e cobrir vários grupos, compartments e recursos com uma única policy.
Suporte entre serviços:
✅ Todos os serviços suportam request.principal.group.tag, request.principal.compartment.tag e target.resource.compartment.tag.
⚠️ Nem todos suportam target.resource.tag (a tag direto no recurso). É preciso consultar a documentação.
any-user + condição de tag: é seguro porque a condição é que filtra, não o any-user. Sem a condição, seria acesso para todo mundo.
Ponto de segurança que a aula não diz, mas que importa: se quem controla as tags controla o acesso, então permissão para aplicar tags vira permissão para dar acesso. Se um usuário puder colocar a tag Role = 'Admin' no próprio grupo, ele se promove sozinho. Por isso, a permissão de usar o namespace de tags usado em policies deve ficar restrita aos administradores. É escalada de privilégio, outra vez.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a principal vantagem do controle de acesso por tags em relação a policies "normais"?
Qual é a diferença entre request.principal.group.tag e target.resource.compartment.tag?
Qual variável de tag nem todos os serviços suportam?
Escreva uma policy que dê a todos os grupos com a tag Equipe.Funcao = 'Rede' permissão para gerenciar a rede no compartment Infra.
Por que a permissão de aplicar tags precisa ser tão protegida quanto a permissão de editar policies?
## Referências
- Documentação oficial da OCI: link da página relacionada

## Demo: tags na prática

- **Cenário:A demo usa uma tag no compartment para decidir onde uma instância pode criar buckets. A instância só consegue criar no compartment que tem a tag certa, e em todos os outros a requisição é recusada.
- **Freeform x defined:**
- **Passo a passo: O que aconteceu, passo a passo

Cenário:

OCI-AA-Demos
├── Dev
├── Prod01   ← recebe a tag; só aqui a instância pode criar bucket
└── Prod02

Quem faz a requisição é uma instância (via dynamic group + instance principal), e não um usuário.

1. Os dois tipos de tag

Tipo	Quem controla	Característica
Freeform	Qualquer usuário	Texto livre, sem gestão e sem lista de valores
Defined	Administradores de tags	Organizada em namespace → chave → valores permitidos

Para policies, usa-se defined tag, porque ela é controlada. As defined tags ficam em Governance & Administration → Tag Namespaces.

2. A tag criada

Namespace: Demo
Chave: environment
Valores permitidos: development, test, QA, production

3. Aplicando no compartment
Identity & Security → Compartments → Prod01 → aba Tags → Add → namespace Demo, chave environment, valor test.

4. Editando a policy do dynamic group (no editor Advanced)

Allow dynamic-group <grupo-das-instancias> to manage buckets in compartment OCI-AA-Demos
  where target.resource.compartment.tag.Demo.environment = 'test'

5. O teste (de dentro da instância, com o OCI CLI autenticando como instance principal)

Criar bucket no Prod02 → ❌ "bucket already exists or you're not authorized"
Criar bucket no Prod01 → ✅ bucket tag01 criado

Pontos de atenção 
Maiúsculas e minúsculas: o namespace e a chave não diferenciam, mas o valor diferencia. 'Test' não casa com test. Detalhe com cara de pegadinha.

Freeform x defined: defined é gerenciada por administradores de tags e tem valores pré-definidos. Freeform é livre. Para controle de acesso, use defined.

Caminho no console: Governance & Administration → Tag Namespaces.

A mensagem de erro é ambígua de propósito: "já existe ou você não tem permissão". A OCI não confirma se o recurso existe para quem não tem acesso, porque dizer "esse bucket existe" já seria vazar informação para um atacante. É um padrão comum de segurança em APIs.

Conexão com o meu lab

Essa demo é a solução "certa" para aquele problema da chave API de admin na osrm-vnic. Em vez de guardar uma chave no disco da VM:
  1.Cria-se um dynamic group com a instância.
  2.A instância se autentica como instance principal (--auth instance_principal no OCI CLI), sem chave nenhuma no disco.
  3.Uma policy dá só o necessário, e uma tag pode limitar onde.

Perguntas de revisão

Qual é a diferença entre freeform tag e defined tag? Qual se usa em policies, e por quê?

Em qual menu do console ficam os Tag Namespaces?

A tag foi criada com o valor test, e a policy foi escrita com 'Test'. Funciona? Por quê?

Por que a mensagem de erro diz "já existe ou não autorizado" em vez de dizer exatamente o problema?

Como uma instância consegue usar o OCI CLI sem ter uma chave API guardada no disco?