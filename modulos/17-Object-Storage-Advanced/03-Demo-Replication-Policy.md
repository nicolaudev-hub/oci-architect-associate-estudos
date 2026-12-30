# Módulo 17 · Aula 03 — Demo: Replication Policy

> 📅 Data: 2026-12-30 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
A demo replica um bucket de Phoenix para Ashburn e confirma, na prática, as regras da aula: o bucket de destino precisa ser criado antes, os objetos que já existiam não são replicados, e o tier do objeto não é copiado (no destino, o objeto fica no tier padrão do bucket de destino). Ela também mostra um truque para replicar objetos antigos (copiá-los "no lugar") e as duas formas de parar a replicação.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar o bucket de destino:** mudar para a região Ashburn → Create bucket → demo-dst (vazio)
- Se usar um bucket que já tem objetos, eles só são sobrescritos se tiverem o mesmo nome de um objeto vindo da origem

**2. Criar a policy na origem (Phoenix):** bucket demo-aa-console → Policies → Replication policy → Create policy
- Região de destino: Ashburn → bucket: demo-dst → Create → status Active
- A replicação começa em alguns minutos

**3. Testar**

| Objeto | Resultado no destino |
|---|---|
| sample01 (já estava na origem) | ❌ Não replicado |
| sample02 (enviado depois da policy) | ✅ Replicado |
| sample03 (enviado em Infrequent Access) | ✅ Replicado, mas em Standard (o tier padrão do bucket de destino) |

**4. Truque: replicar objetos antigos**
- Objeto → Actions → Copy → destino: o próprio bucket, com o mesmo nome (copy in place), sobrescrevendo
- Isso atualiza o timestamp do objeto, que passa a contar como novo e é replicado ✅
- Para muitos objetos: um script com a OCI CLI que lista todos os objetos e faz o copy in place de cada um

**5. Economizar no destino**
- Como o tier não é replicado, crie uma lifecycle policy no bucket de destino para mover os objetos para Infrequent Access ou Archive

**6. Parar a replicação**

| Onde | O que acontece |
|---|---|
| No destino: Policies → Stop | O destino volta a ser gravável. Na origem, a policy aparece com erro, e a única opção é apagá-la |
| Na origem: Delete policy | A replicação para. No destino, os objetos continuam lá e o bucket volta a ser gravável (some o aviso de "replication bucket, read-only") |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O script de "copy in place" com a OCI CLI é um ótimo primeiro exercício de automação. Algo como:

    for obj in $(oci os object list -bn <bucket> --query 'data[].name' --raw-output | jq -r '.[]'); do
      oci os object copy -bn <bucket> --source-object-name "$obj" \
        --destination-region <região> --destination-bucket <bucket> \
        --destination-object-name "$obj"
    done

(é um esboço: confira os parâmetros com oci os object copy --help antes de rodar)

Para o seu lab, a replicação de São Paulo para Vinhedo é a escolha natural, por serem as duas regiões brasileiras (bom para residência de dados, LGPD). Antes de montar, confira se a sua conta está inscrita em Vinhedo e se a cota gratuita do Object Storage vale nas duas regiões. Lembre que, com a replicação, cada GB é cobrado duas vezes (uma em cada região).

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Crie o bucket de destino antes da policy.
- Objetos já existentes não são replicados.
- Truque para replicar os antigos: copy in place (atualiza o timestamp).
- O tier não é replicado: o objeto entra com o tier padrão do bucket de destino.
- Para economizar no destino: lifecycle policy no próprio bucket de destino.
- Parar pelo destino → a policy da origem fica com erro e precisa ser apagada.
- Apagar a policy na origem → os objetos do destino continuam lá, e o bucket volta a ser gravável.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que o sample01 não foi replicado?
2. Como fazer os objetos antigos serem replicados sem enviá-los de novo?
3. O que aconteceu com o tier do sample03 no destino? Como economizar no destino?
4. O que acontece com a policy da origem se a replicação for parada no destino?
5. Depois de apagar a policy na origem, o que acontece com os objetos e com o bucket de destino?
## Referências
- Documentação oficial da OCI: link da página relacionada
