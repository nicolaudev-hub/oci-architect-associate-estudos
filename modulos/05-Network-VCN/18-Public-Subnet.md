# Módulo 05 · Aula 18 — Subnet Publica

> 📅 Data: 2026-12-20 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
Esta aula é quase toda revisão, mas junta tudo o que é preciso para uma VM numa subnet pública falar com a internet. O ponto central: ser pública é o que permite atribuir IP público às VNICs. Sem isso, nenhuma VM da subnet pode ter IP público.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| No console, em Subnet Access, a opção Public Subnet já vem marcada por padrão.
Subnet pública = permissão para ter IP público. O IP público é atribuído à VNIC da instância, não à instância como um todo.
Se a subnet for privada, não dá para atribuir IP público a nenhuma VM dela.

O checklist completo para a internet funcionar

1. Subnet PÚBLICA                    (decidido na criação, não muda depois)
2. VM com IP PÚBLICO na VNIC
3. Internet Gateway criado
4. Route table: 0.0.0.0/0 → IGW
5. Security list / NSG com as portas abertas

É o mesmo checklist das 4 condições da aula 5.12, agora incluindo o passo de criar o IGW.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com o lab

Para conferir os 5 itens nas suas VMs, abra no console a instância → Attached VNICs. Lá aparecem o IP privado, o IP público e a subnet da VNIC. É o mesmo caminho que você vai seguir ao preparar a A1 para o Caddy.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Pública é o padrão no console.
O IP público fica na VNIC, a placa de rede virtual, que é também onde se aplica o NSG.
Subnet pública não significa VM exposta automaticamente. Ela só permite o IP público. Ainda é preciso IGW + rota + regra de segurança.
Subnet privada = impossível ter IP público. Se uma questão sugerir "subnet privada com IP público", está errada.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é a opção padrão em "Subnet Access" ao criar uma subnet?
O IP público é atribuído à instância ou à VNIC?
Uma subnet pública expõe as VMs automaticamente? O que mais é necessário?
## Referências
- Documentação oficial da OCI: link da página relacionada