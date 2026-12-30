# Módulo 15 · Aula 10 — Tiers do Object Storage

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Os tiers equilibram custo e velocidade de acesso. O Standard é mais caro, mas imediato. O Infrequent Access é mais barato, imediato, mas cobra por GB lido e exige que o objeto fique pelo menos 31 dias. O Archive é o mais barato de todos, mas exige 90 dias e precisa de um restore (cerca de 1 hora) antes de o objeto poder ser lido. O tier padrão do bucket (Standard ou Archive) é escolhido na criação e não muda depois.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os dois tipos de bucket**

| Default tier do bucket | O que pode conter |
|---|---|
| Standard | Uma mistura de objetos em Standard, Infrequent Access e Archive. O tier de cada objeto pode ser definido no upload e mudado depois |
| Archive | Só objetos em Archive |

- O default tier do bucket não pode ser mudado depois da criação
- Todo objeto tem um tier, que define o custo de armazenamento e as taxas de leitura

**Os 3 tiers**

| | Standard | Infrequent Access (Cool) | Archive |
|---|---|---|---|
| Para quê | Acesso rápido, imediato e frequente | Acesso raro, mas imediato quando preciso | Acesso raríssimo, guardado por muito tempo |
| Custo de armazenamento | O mais alto | Mais baixo que o Standard | O mais baixo |
| Taxa de leitura | Não | Sim, por GB lido | Precisa de restore |
| Retenção mínima | Nenhuma | 31 dias | 90 dias |
| Acesso | Imediato | Imediato | Restore de cerca de 1 hora (o objeto volta para o Standard) |
| Auto-tiering | Pode ser ativado (no bucket Standard) | — | — |
| Exemplos | Imagens, logs, vídeos, Hadoop/big data | Backup de dados on-premises | Compliance, auditoria, dados históricos |

**A retenção mínima, na prática**
- Se você apagar ou sobrescrever um objeto do Infrequent Access antes de 31 dias, paga proporcionalmente como se ele tivesse ficado os 31 dias inteiros
- O mesmo vale para o Archive, com 90 dias  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Os mínimos de 31 e 90 dias mudam a escolha do tier dos backups:
- Backups diários que você apaga depois de 7 dias → Standard. Em Infrequent Access, você pagaria 31 dias por cada um.
- Backups mensais que você guarda por um ano → Infrequent Access ou Archive fazem sentido.

Uma regra prática: o tier mais barato só compensa se o objeto ficar lá mais tempo que a retenção mínima. E, para o Archive, pense no restore: se o GPS cair e você precisar do backup na hora, uma hora de espera pode ser demais. O backup "de emergência" deve ficar em Standard.

Uma pergunta típica de prova (e de entrevista): "Precisamos guardar logs de auditoria por 7 anos, quase nunca consultados, ao menor custo." Resposta: Archive.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Default tier do bucket: só Standard ou Archive, e não muda depois.
- Um bucket Standard pode ter objetos nos 3 tiers. Um bucket Archive só tem Archive.
- Infrequent Access: retenção mínima de 31 dias + taxa por GB lido + acesso imediato.
- Archive: retenção mínima de 90 dias + restore de cerca de 1 hora antes de ler.
- O restore devolve o objeto ao Standard para acesso.
- Apagar antes da retenção mínima = paga o período mínimo inteiro.
- O auto-tiering só existe em buckets Standard.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais tiers podem ser o default de um bucket? Dá para mudar depois?
2. Que tipos de objeto um bucket Archive pode conter?
3. Quais são as retenções mínimas do Infrequent Access e do Archive? O que acontece se você apagar antes?
4. Qual tier cobra por GB lido?
5. O que é preciso fazer antes de ler um objeto do Archive, e quanto tempo leva?
6. Para backups diários apagados depois de 7 dias, qual tier é mais adequado? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada
