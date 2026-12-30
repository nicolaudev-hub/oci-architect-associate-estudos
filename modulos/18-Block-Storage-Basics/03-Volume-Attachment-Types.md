# Módulo 18 · Aula 03 — Tipos de attachment de volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Existem duas formas de conectar um block volume a uma VM. O iSCSI conecta o volume pela rede, usando a pilha de armazenamento do próprio sistema operacional, sem o hypervisor no meio. Exige comandos extras dentro da VM, mas dá o maior desempenho (IOPS). O paravirtualizado usa as APIs do hypervisor, e o volume aparece como um disco local, sem nenhum comando extra. É mais simples, mas o overhead da virtualização reduz o IOPS máximo em volumes grandes.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os 2 tipos de attachment**

| | iSCSI | Paravirtualizado |
|---|---|---|
| Como funciona | O SO usa a sua própria pilha de armazenamento + a virtualização da placa de rede | O SO usa as APIs do hypervisor para acessar o volume como se fosse local |
| Hypervisor envolvido? | Não | Sim |
| Configuração na VM | Exige comandos extras (conectar o iSCSI) antes de usar o volume | Sem comandos extras: o disco já aparece |
| Desempenho | Maior IOPS | IOPS máximo menor em volumes grandes, por causa do overhead |
| Quando usar | Quando o desempenho de IOPS é o mais importante | Quando a simplicidade importa mais |

**Termos**
- iSCSI: um protocolo que transporta comandos de disco (SCSI) pela rede (IP)
- Paravirtualização: uma técnica de virtualização leve, mais eficiente que a virtualização completa, em que o SO sabe que é virtual e conversa direto com o hypervisor
- IOPS: operações de entrada e saída por segundo, a medida principal de desempenho de um disco
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Você já viu o paravirtualizado em outro contexto: nas launch options da criação de instâncias (13.9) e nos modos de inicialização do BYOI (13.4 e 13.12). É a mesma ideia: o sistema convidado sabe que está virtualizado e conversa direto com o hypervisor, em vez de fingir que é um hardware físico.

No lab, o paravirtualizado é o mais prático: anexou, o disco aparece no lsblk, é só formatar e montar. O iSCSI faz mais sentido quando você precisa do máximo de desempenho, como num banco de dados pesado.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Dois tipos: iSCSI e paravirtualizado.
- iSCSI: sem hypervisor, com comandos extras na VM, com o maior IOPS.
- Paravirtualizado: com o hypervisor, sem comandos extras, com menos IOPS em volumes grandes.
- "IOPS é o mais importante" → iSCSI.
- "Configuração mais simples" → paravirtualizado.
- Lembrete (18.2): a criptografia em trânsito é para attachments paravirtualizados em VMs.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os dois tipos de attachment de um block volume?
2. Em qual deles o hypervisor está envolvido?
3. Qual exige comandos extras dentro da VM antes de usar o volume?
4. Por que o paravirtualizado tem um IOPS máximo menor em volumes grandes?
5. Se o desempenho de IOPS for o mais importante, qual tipo usar?
## Referências
- Documentação oficial da OCI: link da página relacionada
