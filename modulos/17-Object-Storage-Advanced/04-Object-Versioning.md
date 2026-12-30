# Módulo 17 · Aula 04 — Object Versioning

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
Com o versionamento ativo, o Object Storage guarda uma versão do objeto a cada upload, sobrescrita ou exclusão. Assim, nada se perde por acidente (ou por um ataque): sempre existe uma versão mais recente e zero ou mais versões anteriores, e todas são cobradas. É ativado por bucket e, depois de ativado, não pode mais ser desativado, só suspenso.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Cria uma versão do objeto a cada upload, sobrescrita ou exclusão
- Ativado no nível do bucket, na criação ou depois
- Não pode ser desativado. Só suspenso
- Protege contra atualização, sobrescrita ou exclusão acidental ou maliciosa
- Sempre há 1 versão mais recente (latest) + 0 ou mais versões anteriores (previous)
- Você paga por todas as versões. As anteriores ficam guardadas até você apagá-las

**Os 3 estados**

| Estado | Upload com o mesmo nome | Exclusão |
|---|---|---|
| Disabled | Sobrescreve. O antigo se perde | Permanente, sem recuperação |
| Enabled | O antigo vira uma versão anterior, o novo vira a mais recente. Cada objeto ganha um ID de versão único | O Object Storage guarda uma versão do objeto apagado |
| Suspended | Igual ao Disabled | Igual ao Disabled |

- No Suspended, as versões criadas antes da suspensão continuam guardadas
- Dá para reativar o versionamento a qualquer momento

**Interação com outros recursos**

| Recurso | O que acontece com versionamento |
|---|---|
| Re-encryption do bucket | As versões existentes também são recriptografadas |
| Lifecycle: arquivar | Pode agir na versão mais recente ou nas anteriores |
| Lifecycle: apagar a mais recente | Ela vira uma versão anterior, e é criado um delete marker |
| Lifecycle: apagar uma anterior | Exclusão permanente |
| Object copy | Só a versão escolhida é copiada |
| Replicação | Não replica as versões anteriores |
| Bucket de destino da replicação | Não pode ter versionamento (é somente leitura) |
| Bucket com retention rules ativas | Não pode ativar versionamento |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O custo é o ponto de atenção do versionamento: se o seu script de backup sobrescreve o mesmo arquivo todo dia, você acaba com 30 versões no mês, todas cobradas. A solução é combinar com uma lifecycle policy que apague as versões anteriores depois de alguns dias (por exemplo, 7). Assim, você tem uma "lixeira" de uma semana para desfazer erros, sem estourar a cota gratuita.

E repare em uma restrição importante para o seu desenho de backup: versionamento e retention rules ativas não convivem no mesmo bucket. Você vai precisar escolher qual proteção usar em cada bucket (a próxima aula de retention rules ajuda a decidir).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Versionamento é por bucket, na criação ou depois.
- Não pode ser desativado, só suspenso (e reativado).
- Suspended = funciona como Disabled, mas guarda as versões antigas.
- Todas as versões são cobradas.
- Lifecycle apagando a versão mais recente → vira anterior + delete marker. Apagando uma anterior → permanente.
- A replicação não leva as versões anteriores.
- Sem versionamento no bucket de destino da replicação nem em buckets com retention rules ativas.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Em que situações o versionamento cria uma nova versão de um objeto?
2. Depois de ativado, dá para desativar o versionamento? O que dá para fazer?
3. Qual é a diferença entre os estados Enabled e Suspended?
4. O que acontece quando uma lifecycle policy apaga a versão mais recente de um objeto? E uma versão anterior?
5. A replicação leva as versões anteriores para o destino?
6. Em que tipos de bucket não é possível ativar o versionamento?
## Referências
- Documentação oficial da OCI: link da página relacionada
