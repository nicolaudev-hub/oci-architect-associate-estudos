# Módulo 18 · Aula 09 — Demo: attachment em várias instâncias — parte 1

> 📅 Data: 2026-12-30 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A primeira parte da demo prepara, no console, um block volume para ser usado por duas instâncias ao mesmo tempo, com leitura e escrita. Três passos: ativar as persistent reservations no volume (um recurso do iSCSI que cria barreiras de acesso entre os nós), anexar o volume às duas instâncias como read/write shareable via iSCSI, e criar um NSG que libere a porta TCP 7777, usada pelo OCFS2 para os nós do cluster se comunicarem.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Ambiente:** duas instâncias (node1 e node2) e um block volume (shared-bv)

**1. Ativar as persistent reservations:** volume → Edit → seção Reservations → ativar → Update → esperar o volume voltar para Available
- É a opção "reservations" que apareceu na criação do volume (18.6)

**Analogia das reservations**
- Sem reservations: só o sistema de arquivos em cluster controla o acesso, como um semáforo. Se alguém "furar o sinal", os dados podem se corromper
- Com reservations: o controle do sistema de arquivos continua, mas o próprio armazenamento cria "barreiras de concreto" que definem qual nó pode acessar o disco
- Benefícios: evita corrupção e melhora o fencing (isolar um nó que perdeu o acesso ou travou)

**2. Anexar às duas instâncias:** volume → Attached instances → Attach to instance
- Com reservations ativas, a única opção é iSCSI
- Acesso: read/write shareable (já vem selecionado)
- Confirmar os avisos sobre o risco de corrupção com sistemas de arquivos em cluster
- Instância: node1 → Attach → repetir para o node2

**3. Criar o NSG do cluster:** Virtual Cloud Networks → demovcn → Security → Network security groups → Create → ocfs2-cluster

| Regra | Origem/destino | Protocolo | Porta |
|---|---|---|---|
| Ingress | CIDR da subnet (10.0.2.0/24) | TCP | 7777 |
| Egress | CIDR da subnet (10.0.2.0/24) | TCP | 7777 |

- Por que um NSG, e não uma regra na security list? Para liberar a porta só para os membros do cluster, e não para todas as instâncias da subnet
- Ingress e egress, para funcionar independentemente das regras da subnet

**4. Associar o NSG às duas instâncias:** instância → Networking → Network security groups → Edit → ocfs2-cluster → Save (no node1 e no node2)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare na escolha do NSG, que retoma o módulo 5: a regra da porta 7777 vale só para as VMs do cluster, e não para qualquer VM que venha a ser criada na subnet. É menor privilégio aplicado à rede, a mesma lógica que você vai usar quando migrar o GPS: liberar a porta do banco só para a VM da aplicação, e não para a subnet inteira.

E o "fencing" é um conceito clássico de clusters: se um nó trava no meio de uma gravação, os outros precisam ter certeza de que ele não vai voltar e gravar por cima. As reservations são uma forma de garantir isso no nível do disco.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Persistent reservations = recurso do iSCSI para vários nós compartilharem um disco com segurança.
- Com reservations ativas, o attachment só pode ser iSCSI.
- Compartilhar com escrita = read/write shareable + sistema de arquivos em cluster.
- O OCFS2 usa a porta TCP 7777 para a comunicação entre os nós.
- NSG = regra só para os membros do cluster. Security list = vale para a subnet inteira.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que são as persistent reservations, e que problema elas resolvem?
2. Com as reservations ativas, que tipo de attachment pode ser usado?
3. Que tipo de acesso a demo usou para anexar o volume às duas instâncias?
4. Que porta o OCFS2 usa para a comunicação entre os nós?
5. Por que a demo criou um NSG em vez de uma regra na security list?
6. Por que criar regras de ingress e de egress no NSG?
## Referências
- Documentação oficial da OCI: link da página relacionada
