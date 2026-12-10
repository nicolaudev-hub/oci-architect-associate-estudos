# Módulo 02 · Aula 7 — Título da aula

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
 As politicas fazem a autorizaçãol da OCI, definem quem pode, oque pode e onde pode.
    Por padrão tudo vem negado. POLICY só permite, não existe deny.
    Menor privilegio, o minimo necessario. 
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  A sintaxe

Allow <subject> to <verb> <resource-type> in <location> where <conditions>
       └ quem ┘    └─── ação (action) ───┘    └ onde ┘     └ opcional ┘

Exemplo:

Allow group 'Production'/'NetworkAdmins' to manage virtual-network-family in compartment Sandbox

2. Subject (quem)

Forma	Exemplo / uso
Grupo	group <domínio>/<grupo>: pessoas
Dynamic group	dynamic-group <domínio>/<grupo>: recursos chamando outros serviços (instância → Object Storage / Vault)
Por OCID	OCID no lugar do nome
any-user	Qualquer usuário da tenancy (com cuidado)
Vários grupos	group dom/A-admins, dom/B-admins

Sem o prefixo do domínio, o Default domain é assumido. Boa prática: escrever sempre ('Default'/'Administrators').

3. Verb (nível de acesso): do menor para o maior

Verb	Permite	Exemplo com objetos
inspect	Listar e observar, sem conteúdo	Saber se o objeto existe, quantos são
read	inspect + ler o conteúdo	Ler o objeto
use	read + alterar o que já existe	Re-criptografar com outra chave
manage	Tudo, inclusive criar e excluir	Criar e excluir objetos

Cada verb é um pacote de operações de API, e os 4 níveis são iguais em todos os serviços.

4. Resource type (em quê)

Nível	Exemplo
all-resources	Tudo, inclusive serviços futuros
Aggregate (família)	virtual-network-family, instance-family, object-family, volume-family, database-family
Individual	vcns, subnets, instances, db-nodes, buckets...

Identity NÃO tem tipo agregado: para usuários, grupos, compartments e policies, é preciso listar cada tipo individual.

5. Location (onde)

Forma	Sintaxe
Tenancy inteira	in tenancy
Compartment pelo nome	in compartment Sandbox
Compartment pelo OCID	in compartment id ocid1.compartment...

6. Condition (opcional): where ..., nas próximas aulas. |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
    As politicas criadas no ambiente OCI definem as permissões que cada individuo terá, definindo oque pode ser feito, em quais recursos e onde pode ser feito.
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
A chave API de admin que estava na osrm-vnic: o certo seria instance principal + dynamic group + policy mínima, sem chave no disco.
Grupo do Terraform (exemplo, sem aplicar):
Allow group 'Default'/'TerraformLab' to manage virtual-network-family in compartment Lab
Allow group 'Default'/'TerraformLab' to manage instance-family in compartment Lab
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Não existe deny: bloquear = não conceder.
inspect < read < use < manage. use altera o que existe, mas não cria nem exclui: isso exige manage.
inspect = metadados; read = conteúdo.
Dynamic group = recurso, não pessoa.
Identity não tem família.
Sem domínio no subject = Default domain.
O nome correto é virtual-network-family.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quais são as 4 partes de uma policy? Qual é opcional?
Coloque os verbs em ordem crescente. Qual é o menor que permite criar?
Qual é a diferença entre inspect e read?
Quando usar dynamic group em vez de group?
Por que, para identity, a policy usa tipos individuais?
O que acontece com Allow group NetworkAdmins to ... sem o domínio?
Escreva uma policy para o grupo Auditores (Default) só ver a lista de instâncias no compartment Producao.
## Referências
- Documentação oficial da OCI: link da página relacionada