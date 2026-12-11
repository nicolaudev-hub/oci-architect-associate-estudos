# Módulo XX · Aula YY — Título da aula

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
A demo usa o where com != para criar uma exceção: o grupo de desenvolvimento ganha acesso à rede no compartment pai inteiro, menos no de Produção. É o "deny que não existe", feito do jeito certo.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Cenário:

OCI-AA-Demos   ← a policy dá acesso aqui (e herda para os filhos)
├── Development
├── QA
└── Production   ← o DevNet NÃO pode mexer aqui

1. A policy do ProdNet (já existia)

Allow group ProdNet to manage virtual-network-family in compartment OCI-AA-Demos

O prodnetadmin01 criou a VCN prodnet01 em Production sem problema. Pela herança (aula 3.1), o acesso vale em todos os filhos.

2. O problema com o DevNet
Copiar a mesma linha e só trocar o grupo para DevNet daria acesso a todos os filhos, inclusive Production. E isso não pode.

3. A solução: condição com !=
No editor Advanced da policy:

Allow group DevNet to manage virtual-network-family in compartment OCI-AA-Demos
  where target.compartment.id != 'ocid1.compartment.oc1..<OCID-da-Production>'
target.compartment.id: o compartment onde está o recurso que o usuário quer mexer.
!=: "diferente de".
O OCID vem de Identity → Compartments → Production → copiar.
O instrutor reforça: feche as aspas simples. Um erro bobo que quebra a policy.

4. O teste com o devnetadmin01

Development e QA: ✅ consegue criar e ver as VCNs.
Production: 🚫 acesso negado.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
Cenário:

OCI-AA-Demos   ← a policy dá acesso aqui (e herda para os filhos)
├── Development
├── QA
└── Production   ← o DevNet NÃO pode mexer aqui
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com o seu lab

Esse é exatamente o cenário Producao x Lab da estrutura que pensamos: se um dia você der a alguém (ou ao Terraform) acesso amplo à tenancy, um != com o OCID do compartment Producao protege o GPS de alterações acidentais. Mas, pela regra de menor privilégio, o ideal para o Terraform continua sendo dar acesso só ao Lab, e não "tudo menos Produção". Liberar só o necessário é mais seguro do que bloquear só o perigoso, porque qualquer compartment novo criado no futuro já nasceria liberado na versão com !=.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
"Acesso a tudo, menos X" → where target.compartment.id != '<OCID>'. É assim que a OCI resolve exceções sem ter deny.
A condição usa o OCID, não o nome. OCID não muda se alguém renomear o compartment; o nome pode mudar.
target, e não request, porque a condição é sobre o recurso (em qual compartment ele está), não sobre quem pede.
Compare com a demo 3.1: lá, a solução para limitar o acesso foi escolher o compartment certo (B:C). Aqui, como são vários compartments liberados e um bloqueado, a solução é condição. As duas resolvem menor privilégio, mas em cenários diferentes:

Cenário	                        Melhor ferramenta
Liberar só um compartment	    O local certo na policy (in compartment A:B:C)
Liberar todos menos um	        Condição com !=
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Por que simplesmente copiar a policy do ProdNet para o DevNet seria um problema?
Escreva a condição que impede um grupo de mexer no compartment de Produção.
Por que usar o OCID do compartment, e não o nome?
Qual é o risco de uma policy "tudo, menos Produção" quando alguém criar um compartment novo no futuro?
## Referências
- Documentação oficial da OCI: link da página relacionada