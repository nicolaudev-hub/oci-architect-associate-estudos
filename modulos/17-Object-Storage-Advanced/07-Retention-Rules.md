# Módulo 17 · Aula 07 — Retention Rules

> 📅 Data: 2026-12-30 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
As retention rules deixam os objetos de um bucket imutáveis (armazenamento WORM: "write once, read many"). Enquanto a regra vale, ninguém consegue modificar nem apagar esses objetos. Existem dois tipos: time-bound (por um período) e indefinite (até a regra ser removida). Uma regra time-bound pode ser travada (lock) de forma irreversível, e aí nem o administrador da tenancy consegue removê-la.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que fazem**
- Protegem contra atualização, sobrescrita ou exclusão, acidental ou maliciosa
- Armazenamento imutável WORM, no Object Storage e no Archive
- Configuradas no nível do bucket

**Os 2 tipos**

| Tipo | Como funciona | Configuração |
|---|---|---|
| Time-bound | Bloqueia modificação e exclusão por um período | Quantidade + unidade de tempo. Lock opcional |
| Indefinite | Bloqueia até a regra ser apagada | Sem duração |

**Retention rule lock (só nas time-bound)**
- Irreversível: nem o administrador da tenancy consegue apagar uma regra travada
- Por isso, há uma espera obrigatória de 14 dias antes de o lock valer, para você testar, mudar ou apagar a regra e o lock
- Depois de travada, a regra só some apagando o bucket

**A duração conta por objeto, a partir da última modificação**
- Exemplo: regra time-bound de 1 ano

| Objeto | Última modificação | Resultado |
|---|---|---|
| OCI test | Há 14 meses | Já passou de 1 ano → pode ser modificado ou apagado |
| OCI demo | Há 3 meses | Protegido por mais 9 meses |

- Um bucket pode ter várias regras. As indefinite são avaliadas antes das time-bound

**Casos de uso**

| Caso | Tipo de regra |
|---|---|
| Compliance regulatório (guardar por X anos, por lei) | Time-bound com lock |
| Governança de dados (o prazo pode mudar) | Time-bound sem lock |
| Legal hold (processo judicial, sem prazo definido) | Indefinite |

**Integração com outros recursos**

| Recurso | Com retention rules |
|---|---|
| Re-encryption do bucket | Permitida (chave da Oracle ou do Vault) |
| Lifecycle: mudar o tier | Permitido |
| Lifecycle: apagar | Não apaga objetos protegidos por regras ativas |
| Replicação | O bucket de origem pode ter retention rules |
| Versionamento | Não pode adicionar retention rules a um bucket com versionamento ativo |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
⚠️ Cuidado com o lock no lab: com uma regra travada de 1 ano, você não consegue apagar os objetos (nem o bucket, já que ele precisa estar vazio para ser apagado) até o prazo terminar, e paga por esse armazenamento o tempo todo. No lab, teste só regras sem lock, ou com lock e apague antes dos 14 dias.

Para o backup do lab, a escolha seria entre:
- Versionamento + lifecycle: mais flexível. Protege contra erros, mas um invasor com permissão pode apagar as versões.
- Retention rule time-bound (por exemplo, 30 dias, sem lock): protege contra exclusão, até por quem tem permissão, mas não deixa sobrescrever nem limpar antes do prazo.

Um desenho comum em empresas é usar os dois em buckets separados: um bucket com versionamento para o dia a dia e outro com retention rule para cópias "imutáveis" contra ransomware.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Retention rules = WORM, no nível do bucket.
- Time-bound (com duração) × indefinite (até apagar a regra).
- O lock só existe em regras time-bound, é irreversível e tem uma espera de 14 dias.
- Regra travada: só some apagando o bucket. Nem o administrador apaga.
- A duração conta para cada objeto a partir da última modificação.
- Indefinite é avaliada antes de time-bound.
- Compliance → time-bound + lock. Governança → time-bound sem lock. Legal hold → indefinite.
- O lifecycle pode mudar o tier, mas não apagar objetos protegidos.
- Retention rules e versionamento não convivem no mesmo bucket.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é armazenamento WORM, e como as retention rules o implementam?
2. Qual é a diferença entre uma regra time-bound e uma indefinite?
3. O que é o retention rule lock? Por que existe a espera de 14 dias?
4. Com uma regra time-bound de 1 ano, um objeto modificado há 14 meses pode ser apagado? E um modificado há 3 meses?
5. Que tipo de regra usar num legal hold? E num requisito de compliance com prazo fixo?
6. Uma lifecycle policy consegue apagar um objeto protegido por uma retention rule? E mudar o tier dele?
## Referências
- Documentação oficial da OCI: link da página relacionada
