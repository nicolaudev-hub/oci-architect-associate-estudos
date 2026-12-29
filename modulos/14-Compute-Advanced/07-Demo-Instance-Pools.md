# Módulo 14 · Aula 07 — Demo: Instance Pools

> 📅 Data: 2026-12-29 · ⏱️ Duração: 13 min

## Resumo em 3 linhas
A demo monta um instance pool do zero e o gerencia à mão. Primeiro cria uma instância-modelo (configurada por cloud-init), depois gera uma instance configuration a partir dela e cria o pool. Em seguida, mostra as operações de gerenciamento: mudar o tamanho (0 → 2 → 1), anexar uma instância existente e desanexar uma instância sem apagá-la.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar a instância-modelo (demo-template)**
- Oracle Linux 9, shape Ampere (A1)
- Advanced options → cloud-init com um script que instala e configura o servidor web sozinho, sem precisar acessar a VM
- VCN demovcn1, subnet pública, sem chave SSH
- Teste no navegador: a página mostra o hostname e o IP ✅

**2. Criar a instance configuration**
- Instância → More actions → Create instance configuration → nome: instance-config-demo

**3. Criar o instance pool**
- Pela instance configuration (Actions → Create instance pool, já vem preenchida) ou por Compute → Instance pools → Create
- Nome, compartment e número de instâncias (pode começar com 0)
- Escolher a instance configuration. Opcional: um padrão próprio para o nome e o hostname das instâncias
- Placement: AD 1 + fault domain (automático) + VCN + subnet
- "+ Another availability domain" → AD 2 ou AD 3, com a mesma VCN e subnet
- Submit → o pool é criado com 0 instâncias

**4. Gerenciar o pool**

| Ação | Como | O que aconteceu na demo |
|---|---|---|
| Aumentar | Edit → número de instâncias: 0 → 2 | Status "scaling". Duas instâncias criadas, uma no AD 1 e outra no AD 3 |
| Anexar | Attach instance → escolher pelo nome ou pelo OCID | A demo-template entrou no pool → 3 instâncias |
| Desanexar | Actions → Detach instance | Opções: encerrar a instância ou substituí-la por uma nova. Sem marcar nada, ela só sai do pool e continua existindo |
| Diminuir | Edit → 2 → 1 | O pool encerra uma das instâncias (terminate) |

- Acompanhe tudo em Work requests  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O segredo dessa demo é o cloud-init: como a instância se configura sozinha ao nascer, qualquer instância criada pelo pool já sai pronta, sem ninguém acessar por SSH. É a base do autoscaling (próxima demo) e de infraestrutura imutável: você não conserta servidores, você substitui.

E dá para fazer no Always Free, com cuidado:
- Instance configurations e instance pools não têm custo. Você paga só as instâncias.
- Use A1 com 1 OCPU / 6 GB por instância e mantenha o pool pequeno, para não passar do total gratuito (4 OCPUs e 24 GB somando todas as A1, incluindo as que você já usa).
- Pode dar "Out of host capacity" na A1, como já aconteceu com você.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Ordem: instância-modelo → instance configuration → instance pool.
- Um pool pode começar com 0 instâncias.
- Um pool pode distribuir instâncias entre vários ADs (e fault domains).
- Dá para anexar uma instância existente ao pool (pelo nome ou OCID).
- Ao desanexar, você escolhe: só tirar do pool, encerrar a instância ou substituí-la por uma nova.
- Diminuir o tamanho do pool encerra instâncias (terminate), não só desliga.
- Durante a mudança, o status do pool é "scaling".
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que a demo usou cloud-init na instância-modelo?
2. Quais são os dois caminhos para criar um instance pool?
3. Como distribuir as instâncias de um pool entre vários ADs?
4. Quais são as opções ao desanexar uma instância de um pool?
5. O que acontece com uma das instâncias quando você diminui o pool de 2 para 1?
6. Um pool pode ser criado com 0 instâncias?
## Referências
- Documentação oficial da OCI: link da página relacionada
