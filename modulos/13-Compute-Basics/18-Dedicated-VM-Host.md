# Módulo 13 · Aula 18 — Dedicated VM Host

> 📅 Data: 2026-12-29 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A demo cria um dedicated VM host, coloca uma VM nele, mostra como a capacidade do host vai sendo consumida e, no fim, tira a VM do host. Como os discos não ficam no host (ficam no serviço de Block Volume), basta encerrar a VM sem apagar o boot volume e criar uma instância nova a partir desse boot volume, fora do host.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar o host:** Compute → Dedicated Virtual Machine Hosts → Create
- Nome: DVH-demo → compartment → availability domain
- Edit shape → DVH.Standard3.64 → shape compatível: VM.Standard3.Flex
- Um host de shape fixo (como DVH.Standard2.52) só aceita os shapes derivados dele
- Escolher o fault domain (FAULT-DOMAIN-1) → Create → acompanhar em Work requests

**2. Página do host**
- Details: OCPUs restantes, memória total, localização, shape do host
- Monitoring: desempenho e status de manutenção do host
- Hosted instances: as VMs que estão rodando nele

**3. Criar uma VM no host** (Create instance a partir do host → nome: from-dvh)
- Placement já vem preenchido: o mesmo AD do host + capacity type dedicated VM host
- Shape VM.Standard3.Flex: as OCPUs e a memória escolhidas são descontadas do host
- Boot volume: continua no Block Volume, fora do host, e o tamanho pode ser mudado

**4. Consumo do host (números da demo)**

| Recurso | Antes | Depois da VM (2 OCPUs / 32 GB) | Depois de subir para 3 OCPUs |
|---|---|---|---|
| Memória restante | 960 GB | 928 GB | — |
| OCPUs restantes | 61 | 59 | 58 |

(A aula 13.17 falava em 60 OCPUs utilizáveis no DVH.Standard3.64. Para a prova, guarde o valor da aula.)

**5. Editar a VM no host**
- O fault domain não pode ser mudado: está preso ao fault domain do host
- Dá para aumentar as OCPUs → Save → a VM reinicia

**6. Tirar a VM do host**
- Terminate na instância, sem marcar "Permanently delete the attached boot volume"
- Create instance (from-deleted) → no mesmo AD, porque o boot volume pertence àquele AD
- Imagem → Boot volumes → escolher o boot volume da VM antiga → o shape muda para um compatível (Intel ou AMD)
- Capacity type normal → Create → a VM agora roda na infraestrutura compartilhada  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O truque do fim da demo vale para qualquer instância, não só no dedicated host: encerrar a VM mantendo o boot volume e recriá-la a partir dele. É assim que se "troca" algo que não dá para editar (capacity type, alguns shapes), mantendo o disco com tudo instalado.

Isso pode ajudar na migração do GPS para a A1? Não diretamente: E2 é x86 e A1 é ARM, então o boot volume da E2 não roda na A1. Por isso a migração é feita com Docker (recriar a aplicação em contêineres), e não movendo o disco.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O shape do host define quais shapes de VM podem rodar nele.
- Um host fica num AD e num fault domain. As VMs nele herdam o fault domain e não podem mudá-lo.
- As OCPUs e a memória das VMs são descontadas da capacidade do host.
- Os boot volumes e block volumes não ficam no host: ficam no serviço de Block Volume.
- Para tirar uma VM do host: encerrar mantendo o boot volume → criar uma instância nova com ele, no mesmo AD.
- Mudar as OCPUs de uma VM no host reinicia a VM.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que define quais shapes de VM podem ser criados num dedicated VM host?
2. O que acontece com a capacidade do host quando você cria ou aumenta uma VM nele?
3. Por que não dá para mudar o fault domain de uma VM num dedicated host?
4. Onde ficam os boot volumes das VMs de um dedicated host?
5. Descreva os passos para tirar uma VM de um dedicated host sem perder o disco.
6. Por que a nova instância precisa ficar no mesmo AD do boot volume?
## Referências
- Documentação oficial da OCI: link da página relacionada
