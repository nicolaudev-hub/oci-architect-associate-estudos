# Módulo 13 · Aula 15 — Capacity Types: Capacity Reservations

> 📅 Data: 2026-12-29 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
Uma capacity reservation guarda capacidade de computação com antecedência, num availability domain específico, para garantir que ela vai estar disponível quando você precisar criar instâncias. Você paga pela reserva mesmo sem usá-la: 85% do preço pela capacidade parada e 100% pelas instâncias criadas nela.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Você cria a reserva antes (AD + shape + quantidade) e depois cria instâncias "contra" essa reserva
- Quando uma instância que usa a reserva é encerrada, a capacidade volta para a reserva
- Não há limite de tamanho nem de tempo: reserve o quanto precisar e apague a reserva quando quiser parar de pagar

**Cobrança**

| Situação | Cobrança |
|---|---|
| Capacidade reservada e não usada | 85% do preço |
| Instância criada na reserva | 100% do preço (preço normal) |
| Reserva apagada | Para de cobrar |

**Casos de uso**
- Grandes necessidades de capacidade: migrações ou lançamento de projetos
- Failover: garantir capacidade no local secundário (recuperação de desastre)
- Manutenção ou variações sazonais de uso
- Margem para picos inesperados de carga

**Limitações**
- A reserva é de um AD: não pode ser compartilhada entre ADs
- Não pode ser movida para outro AD nem para outra tenancy
- Não funciona com dedicated VM host
- A capacidade é alocada na criação da reserva. Se não houver o suficiente, a reserva é criada com o que for possível (pediu 20, só havia 10 → reserva com 10)
- As instâncias ficam limitadas ao shape definido na configuração da reserva  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O lab não precisa de reservas (ela cobra mesmo parada). Mas o conceito tem tudo a ver com algo que você já viveu: a mensagem "Out of host capacity" ao tentar criar uma A1 Always Free. É justamente o problema que a capacity reservation resolve para empresas: garantir que a capacidade exista na hora que importa (num failover, por exemplo).

Na AWS, o equivalente são as On-Demand Capacity Reservations.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Capacidade não usada: 85%. Instância na reserva: 100%. Esses números caem!
- A reserva é por availability domain, e não muda de AD nem de tenancy.
- Sem limite de tamanho ou de duração. Apagar a reserva = parar de pagar.
- Não combina com dedicated VM host.
- Capacidade insuficiente → a reserva é criada parcialmente (pediu 20, ficou com 10), e não dá erro.
- O shape das instâncias é o da configuração da reserva.
- Comparação rápida: preemptible = paga 50% e pode perder a VM. Reservation = paga até sem usar, mas a capacidade é garantida.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é uma capacity reservation e qual problema ela resolve?
2. Quanto se paga pela capacidade reservada e não usada? E por uma instância criada na reserva?
3. O que acontece com a capacidade quando uma instância da reserva é encerrada?
4. Você pediu uma reserva de 20 instâncias e só havia 10. O que acontece?
5. Uma reserva pode ser movida para outro AD? E usada com dedicated VM host?
6. Cite dois cenários em que uma capacity reservation faz sentido.
## Referências
- Documentação oficial da OCI: link da página relacionada
