# Módulo 02 · Aula 9 — Compartments Quotas + Demo

> 📅 Data: 2026-12-09 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
Quotas permitem ao administrador limitar quanto de cada recurso um compartment pode consumir (ex.: "a tenancy pode usar no máximo 10 bare metal, e a Produção, só 4"). Os budgets controlam o gasto em dinheiro de um compartment, com alertas.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  Sintaxe da quota policy

set <família> quota <nome-da-quota> to <valor> in <tenancy | compartment X>

Exemplo: no máximo 4 VCNs no compartment Producao.

set vcn quota vcn-count to 4 in 
compartment Producao

Parte	        No exemplo	                    O que é
Ação	        set	                            O que fazer com a quota
Família	        vcn	                            O serviço (compute-core, vcn, database...)
Nome da quota	vcn-count	                    O item limitado (depende da família)
Valor	        4	                            O limite
Local	        in compartment Producao	        Tenancy inteira ou um compartment

Os nomes exatos estão na documentação (Help → Quota syntax → Available Quotas by Service).

2. As 3 ações

Ação	    O que faz
set	        Define um limite (ex.: no máximo 4)
unset	    Remove a quota e volta ao service limit padrão
zero	    Coloca a quota em zero: na prática, proíbe o recurso

3. Padrão "bloquear tudo + exceção" (exemplo do Exadata)

zero database quota /*exadata*/ in tenancy
unset database quota /*exadata*/ in compartment Producao
Linha 1: zera o Exadata na tenancy inteira (/*exadata*/ é um curinga).
Linha 2: exceção para a Produção, que volta ao limite padrão.

4. Budgets Valor mensal para um compartment + limite percentual. Quando o gasto real ou a previsão atinge o limite, chega um alerta.

5. Na demo

Menu → Governance & Administration → Limits, Quotas and Usage: mostra Service limit (teto da Oracle na região), Usage (uso no compartment filtrado) e Available (o que resta na tenancy inteira).
Boa prática do instrutor: primeiro zero, depois set com o valor desejado.
Compartment aninhado precisa do caminho com dois-pontos, sem incluir o root:
zero vcn quota vcn-count in compartment Demos:OCI-AA-Demos
set vcn quota vcn-count to 1 in compartment Demos:OCI-AA-Demos
Teste: a 1ª VCN foi criada; a 2ª falhou com "compartment quota exceeded", mostrando o OCID da quota. |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
 As cotas de compartimento são utilizadas para delimitar o limite de recursos em seus respectivos compartimentos e são definidos pelo admin da tenancy normalmente o da tenancy, ou quem tiver permissão para gerenciar quotas), justamente para controlar o consumo dos outros compartments.
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
O alerta de US$ 1 (previsto e real) da sua conta PAYG é um budget: avisa, mas não impede.
No futuro compartment Lab: zero nos shapes pagos + set só no Always Free. Se o Terraform errar, a OCI recusa, em vez de só mandar e-mail depois. Prevenir > alertar.
Exercício: abrir Limits, Quotas and Usage, filtrar Compute em sa-vinhedo-1 e ver o limite da A1 (4 OCPUs / 24 GB) já todo usado pela offgrid-server
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Quota ≠ service limit. O service limit é o teto definido pela Oracle; a quota é o limite que você define dentro desse teto.
unset não zera: devolve ao service limit. Quem zera é o zero.
Budget só alerta, não bloqueia. Para impedir, use quota (zero).
Policy de IAM = quem pode; quota = quanto pode. Um usuário com manage pode ser barrado pela quota.
Compartment aninhado → caminho com : na quota.
Available reflete a tenancy inteira
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a diferença entre quota e service limit?
Qual é a diferença entre unset e zero?
Escreva uma quota que limite o compartment Lab a no máximo 2 VCNs.
Como permitir Exadata só no compartment Producao e bloquear em todo o resto?
Um budget consegue impedir a criação de um recurso? Se não, o que consegue?
Usuário com manage instance-family no Lab, mas a quota de cores lá está em zero. Ele consegue criar a VM?
Como escrever o local de uma quota para o compartment Lab, que está dentro de Projetos?
## Referências
- Documentação oficial da OCI: link da página relacionada