# Módulo 15 · Aula 13 — Object Lifecycle Management

> 📅 Data: 2026-12-30 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
As lifecycle policies automatizam o que acontece com os objetos ao longo do tempo: mover para o Infrequent Access, mover para o Archive ou apagar, conforme regras de idade. Elas valem para objetos, versões antigas e multipart uploads incompletos, e podem ser filtradas pelo nome (por prefixo ou por padrão com curingas). As regras também se aplicam aos objetos que já estavam no bucket antes de a policy ser criada.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que as regras fazem e onde agem**

| Ações | Recursos |
|---|---|
| Mover para o Infrequent Access | Objetos |
| Mover para o Archive | Versões de objetos (com versionamento ativo ou suspenso) |
| Apagar | Multipart uploads não finalizados (uncommitted) ou com falha |

**Regras importantes**
- Uma regra de apagar sempre tem prioridade sobre uma regra de mover o mesmo objeto
- Com o auto-tiering ativo, não dá para criar regras que movam para o Infrequent Access
- Até 1.000 regras por bucket
- Em buckets Archive, só regras de apagar são suportadas
- Valem também para os objetos que já existiam: com uma regra de "arquivar após 30 dias", um objeto de 40 dias é arquivado logo

**Filtros por nome**

| Filtro | Como compara | Curingas? | Exemplo |
|---|---|---|---|
| Prefix matching | Os caracteres do começo do nome, exatamente | Não | training/oci casa com training/oci/os.jpg |
| Pattern matching | O nome inteiro | Sim | *.jpg casa com oci.jpg e training/oci/test.jpg |

**Ordem de avaliação dos filtros**
1. Exclusões por padrão (exclude pattern)
2. Inclusões por padrão (include pattern)
3. Inclusões por prefixo (include prefix)

- Mnemônico: primeiro o que sai, depois o padrão que entra, por último o prefixo

**Opções de regra**
- Mover ou apagar todos os objetos do bucket
- Mover ou apagar só os objetos que passam nos filtros de nome (prefixo e/ou padrão)
- Apagar multipart uploads incompletos ou com falha
- Com versionamento: mover ou apagar as versões anteriores e a versão mais recente (também com filtros)

**Exemplo do slide**
- Standard → Archive 30 dias depois da criação ou da última atualização
- Apagar do Archive depois de 180 dias
- Outra regra: apagar multipart uploads incompletos depois de 5 dias
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Um conjunto de regras para o bucket de backup do lab, usando os prefixos da aula 15.3:

| Regra | Filtro | Ação |
|---|---|---|
| 1 | Prefixo backups/diario/ | Apagar após 7 dias |
| 2 | Prefixo backups/mensal/ | Archive após 31 dias, apagar após 365 dias |
| 3 | Multipart uploads | Apagar os incompletos após 2 dias |

Assim, os diários ficam no Standard (por isso apagar em 7 dias não gera cobrança mínima) e só os mensais vão para o Archive, onde ficam bem mais que os 90 dias mínimos.

Um cuidado: como a policy vale para o que já está no bucket, uma regra de apagar mal escrita pode apagar backups antigos na hora. Teste os filtros num bucket de teste primeiro, ou ative o versionamento como rede de segurança.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Ações: Infrequent Access, Archive e apagar.
- Recursos: objetos, versões e multipart uploads incompletos.
- Apagar > mover (o delete sempre vence).
- Auto-tiering ativo = sem regras para o Infrequent Access.
- Até 1.000 regras por bucket.
- Bucket Archive = só regras de apagar.
- A policy também vale para os dados que já estavam no bucket.
- Prefixo: começo do nome, sem curingas. Padrão: nome inteiro, com curingas.
- Ordem: exclude pattern → include pattern → include prefix.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais ações uma lifecycle policy pode executar, e sobre quais recursos?
2. Se uma regra manda mover e outra manda apagar o mesmo objeto, qual vence?
3. O que muda nas regras quando o auto-tiering está ativo? E num bucket Archive?
4. Uma lifecycle policy afeta os objetos que já estavam no bucket? Dê um exemplo.
5. Qual é a diferença entre prefix matching e pattern matching?
6. Qual é a ordem de avaliação dos filtros de nome?
## Referências
- Documentação oficial da OCI: link da página relacionada
