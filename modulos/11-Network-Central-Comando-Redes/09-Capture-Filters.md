# Módulo 11 · Aula 09 — Capture Filters

> 📅 Data: 2026-12-28 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
Um capture filter define qual tráfego deve ser capturado pelos flow logs ou pelo VTAP. Capturar todo o tráfego pode prejudicar o desempenho, então o filtro seleciona só o que interessa. O ponto mais importante da aula: as regras são avaliadas em ordem, e a primeira que corresponder ao pacote vence. Por isso, a ordem das regras muda o resultado.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Para que serve:** escolher qual tráfego entra nos flow logs ou no VTAP. Capturar tudo pode degradar o desempenho.

**Regras básicas**
- Um VTAP precisa ter um capture filter associado
- Cada capture filter tem de 1 a 10 regras
- As regras são examinadas em ordem, e a primeira que corresponder é executada. As outras são ignoradas para aquele pacote

**Os campos de uma regra**

| Campo | Opções |
|---|---|
| Ação | Include (incluir) ou Exclude (excluir) |
| Direção do tráfego | Ingress ou egress |
| CIDR de origem e de destino | Se ficar em branco, vale para qualquer IP |
| Protocolo | Se ficar em branco, vale para qualquer protocolo |
| Portas de origem e de destino | — |

**O exemplo da arquitetura**
- Origem do VTAP: um Load Balancer que distribui tráfego web para os servidores da subnet A
- Destino do VTAP: um Network Load Balancer
- Regra: ingress → origem 0.0.0.0/0 (internet) → destino: o CIDR da subnet A → TCP → porta 80
- Objetivo: capturar o tráfego HTTP que chega da internet, para identificar tráfego anômalo

**A ordem importa: o exemplo do 10.1.1.1**
Objetivo: capturar todo o tráfego de 10.1.0.0/16, exceto o de 10.1.1.1.

| Ordem | Regras | Resultado para um pacote de 10.1.1.1 |
|---|---|---|
| ✅ Certa | 1º Exclude 10.1.1.1/32 → depois Include 10.1.0.0/16 | Corresponde à regra 1 → excluído |
| ❌ Errada | 1º Include 10.1.0.0/16 → ... → 3º Exclude 10.1.1.1/32 | Corresponde à regra 1 → incluído, e a regra 3 nem é avaliada |

Regra de ouro: a exceção (mais específica) vem antes da regra geral.
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Repare no contraste com as regras de segurança da OCI:
- Security lists e NSGs: não existe ordem. Vale a união das regras, e basta uma permitir (aula 5.26).
- Capture filters: a ordem importa, e a primeira correspondência vence.

E o capture filter funciona exatamente como o iptables do Linux, que também lê as regras de cima para baixo e para na primeira que corresponder. Por isso, no iptables, uma regra de bloqueio específica precisa vir antes de uma liberação geral. É o mesmo raciocínio.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Capture filter → usado por flow logs e VTAP.
- Um VTAP precisa de um capture filter.
- De 1 a 10 regras por capture filter.
- Avaliação em ordem, e a primeira correspondência vence. Mudar a ordem muda o comportamento.
- Ações: include ou exclude. Direção: ingress ou egress.
- CIDR ou protocolo em branco = qualquer um.
- As exceções (exclude específico) vêm antes das regras gerais (include amplo).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Para que serve um capture filter? Em quais ferramentas ele é usado?
2. Quantas regras um capture filter pode ter?
3. Como as regras são avaliadas? O que acontece depois que uma regra corresponde a um pacote?
4. Você quer capturar o tráfego de 10.1.0.0/16, exceto o de 10.1.1.1. Em que ordem devem ficar as regras? Por quê?
5. Qual é a diferença entre a forma como a OCI avalia as security lists e a forma como avalia os capture filters?
## Referências
- Documentação oficial da OCI: link da página relacionada
