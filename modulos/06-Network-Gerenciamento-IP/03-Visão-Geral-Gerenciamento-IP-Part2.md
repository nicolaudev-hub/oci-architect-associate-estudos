# Módulo 06 · Aula 3 — Gerenciamneto de IP Part2

> 📅 Data: 2026-12-22 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A parte 2 revisa os IPs privados e públicos e traz duas informações novas: o IP público é sempre atribuído a um IP privado (não à instância) e IP público na OCI não tem custo, nem mesmo o reservado que esteja parado, sem uso.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| O que há de novo

1. O IP público fica preso a um IP privado

Instância → VNIC → IP privado → (opcional) IP público

Ele nunca é atribuído diretamente à instância. Por isso uma instância pode ter vários IPs públicos: um para cada IP privado, em cada VNIC.

2. As condições para o IP público funcionar (a mesma lista da aula 5.12)

Internet Gateway criado na VCN
Route table com 0.0.0.0/0 → IGW
Security list (ou NSG) com as portas liberadas

3. 💰 IP público não tem custo

Nem o efêmero, nem o reservado
Nem mesmo um reservado sem associação a recurso nenhum  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com o lab

Isso resolve a dúvida da aula anterior: o IP reservado não pesa no seu orçamento de US$ 1. Então, para o GPS na A1 com domínio, o caminho é:

Reservar um IP público
Trocar o IP efêmero da A1 pelo reservado
Apontar o DNS do domínio para ele

Assim, mesmo que você recrie a A1 no futuro, o domínio continua funcionando.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
O IP público é sempre atribuído a um objeto de IP privado.
Um recurso pode ter vários IPs públicos (várias VNICs × vários IPs privados).
IP público na OCI = sem cobrança, inclusive o reservado ocioso. Isso difere de outras nuvens: na AWS, por exemplo, IPs públicos são cobrados. Vale lembrar quando você chegar na trilha AWS.
Toda instância tem pelo menos um IP privado primário.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
A que o IP público é atribuído: à instância, à VNIC ou ao IP privado?
Como uma instância pode ter vários IPs públicos?
Um IP reservado que não está associado a nenhum recurso gera cobrança?
## Referências
- Documentação oficial da OCI: link da página relacionada