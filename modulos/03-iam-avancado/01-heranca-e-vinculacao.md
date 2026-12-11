# Módulo 03 · Aula 1 — Herança e vinculação de politicas para compartimentos

> 📅 Data: 2026-12-10 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
Herança: uma permissão dada num compartment desce automaticamente para todos os compartments filhos, netos etc.
Vinculação (attachment): o compartment onde a policy fica guardada define quem pode editar ou excluir essa policy.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Herança: a permissão desce, nunca sobe

Root (tenancy)
└── A   ← policy: NetworkAdmin pode gerenciar VCN em A
    └── B   ← herda: pode gerenciar VCN aqui também
        └── C   ← herda: aqui também
Exemplo da aula: Allow group Domain1/NetworkAdmin to manage virtual-network-family in compartment A dá acesso em A, B e C.
É por isso que a policy padrão dos Administrators, que fica no root e não pode ser editada nem excluída, dá acesso a todos os compartments da tenancy.
Repare que nessa policy padrão o grupo não tem prefixo de domínio, então ele é do Default domain (aquela regra da aula 2.7).

2. Vinculação: onde a policy mora
Ao criar uma policy, você escolhe em qual compartment ela fica. Isso não muda o alcance da permissão, mas muda quem administra a policy:

Policy no root → só quem gerencia policies na tenancy pode alterá-la.
Policy no C → qualquer um que gerencia policies no C pode alterá-la (e também quem está acima, por herança).

3. O caminho muda conforme o lugar da vinculação
Objetivo: NetworkAdmin gerenciar VCN só no C. A permissão é a mesma, o que muda é onde fica a policy e, por isso, como você escreve o caminho:

Vinculada em	Como escrever	        Quem pode editar a policy
C	            in compartment C	    Quem gerencia policies em C (ou acima)
B	            in compartment C	    Quem gerencia policies em B (ou acima)
A	            in compartment B:C	    Quem gerencia policies em A (ou acima)
Root	        in compartment A:B:C	Só quem gerencia policies na tenancy

Por que o caminho cresce: cada compartment só "enxerga" os filhos diretos. O A não sabe que o C existe, só vê o B. Então, a partir do A, é preciso dizer o caminho: B:C. É o mesmo : da quota com compartment aninhado (aula 2.9).

4. Boas práticas

Defina, conforme o projeto, quem serão os administradores de policies e em qual compartment as policies vão ficar.

Se precisar de mais administradores de policies, restrinja cada um a um compartment: eles podem criar policies, mas só para os recursos dali.

A aula considera boa prática deixar a policy no próprio compartment que ela afeta: fica mais organizado.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
Herança é o processo que concede as mesmas permissões existentes em um compartimento passa para seus compartimentos filhos e netos, vinculação ou (attachment) o compartimento onde a policy fica guardada deine quem pode editar ou excluir essa policy 
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Pensando na estrutura que sugerimos (Producao, Infra, Lab): a policy do grupo TerraformLab pode ficar vinculada no próprio compartment Lab, com in compartment Lab. Mas atenção ao outro lado da regra: quem tiver permissão de gerenciar policies no Lab pode editar essa policy. Por isso, o usuário do Terraform não deve receber manage policies. Senão ele conseguiria aumentar as próprias permissões, o que é uma escalada de privilégio clássica.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Herança só desce. Uma permissão no C não dá acesso ao B nem ao A.
O lugar da vinculação não muda o alcance da permissão. Muda só quem pode gerenciar a policy e como o caminho é escrito.
Caminho com :, a partir do compartment onde a policy está vinculada. O compartment da vinculação não entra no caminho (no root, você começa por A:...).
A policy padrão dos Administrators (no root) não pode ser editada nem excluída.
Pegadinha provável: "uma policy vinculada no root com in compartment C funciona para o compartment C aninhado?" → não, precisa do caminho completo A:B:C.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Uma policy dá acesso ao compartment A. O usuário consegue mexer nos recursos do C, que é neto de A? Por quê?
E o contrário: uma permissão no C dá acesso ao A?
O que muda quando você vincula a mesma policy no root em vez de no C?
Escreva o local de uma policy vinculada no root que dê acesso só ao compartment C (Root → A → B → C).
Por que a policy padrão do grupo Administrators dá acesso a todos os compartments?
Por que é perigoso dar manage policies no compartment onde está a própria policy do usuário?
## Referências
- Documentação oficial da OCI: link da página relacionada