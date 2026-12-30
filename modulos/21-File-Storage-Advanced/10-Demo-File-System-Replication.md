# Módulo 21 · Aula 10 — Demo: replicação do file system

> 📅 Data: 2026-12-30 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
A demo cria uma replicação de um file system de Phoenix para Ashburn, gerando o file system de destino na hora. Enquanto a replicação está ativa, o destino não pode ser exportado (montado). Para usar os dados replicados sem parar a replicação, cria-se um clone a partir do snapshot mais recente do destino e exporta-se o clone. Detalhe: a demo diz que o intervalo mínimo é de 15 minutos, enquanto a aula 21.9 dizia 60.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **1. Estimar o intervalo:** File system → aba Replications → Actions → Replication estimator
- Calcula o intervalo ideal pela atividade do file system. Sem atividade suficiente, sugere 60 minutos

**2. Criar a replicação:** Create replication
- Nome: Replication-demo
- Intervalo: a demo usou 60 minutos (e disse que o mínimo é 15)
- Resource lock: no lock

**3. Target file system**

| Opção | Como |
|---|---|
| Usar um existente | Informar o OCID de um file system criado antes, que nunca tenha sido exportado |
| Criar um novo | Nome (replicated) + região de destino + AD + compartment |

- Região de destino: aparecem as regiões em que a tenancy está inscrita. A recomendação é escolher as regiões preferenciais, pelo desempenho e pela proximidade geográfica
- Create → depois de alguns minutos, o progresso chega a 100%

**4. O destino em Ashburn:** Storage → File Systems → replicated
- Aba Exports: não dá para exportar, porque o file system é o destino de uma replicação em andamento

**5. Usar os dados replicados sem parar a replicação**
- File system de destino → Snapshots → o snapshot mais recente → Clone (21.5)
- Exportar o clone num mount target → montar
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O truque do "clone do snapshot do destino" serve para testar a recuperação de desastres sem interromper nada: você monta uma cópia dos dados replicados, confere se está tudo lá e apaga o clone. É o equivalente, no File Storage, ao "testar a restauração" que comentamos no Block Volume (19.7). Um plano de DR que nunca foi testado não é um plano.

Sobre a divergência do intervalo: é possível que o mínimo tenha diminuído de 60 para 15 minutos depois da gravação da aula teórica (a demo costuma ser mais recente). Vale anotar na lista de "conferir antes do exame", junto com a da criptografia com chave do cliente na replicação do Block Volume (19.18).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A replicação é criada na aba Replications do file system de origem.
- O Replication estimator sugere o intervalo (60 minutos, se não conseguir calcular).
- ⚠️ Divergência: a aula 21.9 diz intervalo mínimo de 60 minutos, e a demo diz 15. Confira na documentação atual antes da prova.
- O target pode ser um file system existente (nunca exportado, pelo OCID) ou criado na hora.
- Durante a replicação, o destino não pode ser exportado.
- Para usar os dados: clonar o snapshot mais recente do destino e exportar o clone.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Para que serve o Replication estimator, e o que ele sugere quando não consegue calcular?
2. Quais são as duas opções para o file system de destino? Qual é a exigência para usar um existente?
3. O que acontece ao tentar exportar o file system de destino durante a replicação?
4. Como usar os dados replicados sem interromper a replicação?
5. Que divergência existe entre a aula e a demo sobre o intervalo mínimo?
## Referências
- Documentação oficial da OCI: link da página relacionada
