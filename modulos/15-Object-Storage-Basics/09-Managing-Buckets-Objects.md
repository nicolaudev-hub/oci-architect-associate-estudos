# Módulo 15 · Aula 09 — Gerenciando buckets e objetos

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
A aula é um panorama das regras e dos recursos de gerenciamento do Object Storage. As regras: nomes com diferença entre maiúsculas e minúsculas, sem buckets dentro de buckets e objetos que não podem ser editados, só substituídos por inteiro. Os recursos: versionamento, pre-authenticated requests, retention rules, replicação, security zones, cópia de objetos e lifecycle policies. Muitos deles vão ganhar aulas próprias.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Regras básicas**
- Os nomes de buckets e objetos diferenciam maiúsculas de minúsculas (case sensitive): Backup.zip e backup.zip são objetos diferentes
- Não existe bucket dentro de bucket (sem aninhamento)
- Objetos de até 10 TiB
- Um objeto não pode ser editado nem receber dados no fim (append): só pode ser substituído por inteiro

**Recursos de gerenciamento**

| Recurso | Para que serve |
|---|---|
| Object versioning | Guarda as versões anteriores dos objetos (protege contra sobrescrita e exclusão acidental) |
| Pre-authenticated requests (PAR) | Dão acesso a um bucket ou objeto sem que a pessoa tenha credenciais próprias |
| Retention rules | Deixam os objetos imutáveis no nível do bucket. Uso: governança, compliance regulatório e exigências legais |
| Replication policy | Replica os objetos automaticamente para outro bucket, na mesma região ou em outra |
| Security zones | Garantem que os recursos sigam os princípios de segurança da Oracle (ex.: buckets numa security zone precisam ser privados) |
| Object copy | Copia objetos para outros buckets, na mesma região ou em outras |
| Object lifecycle policies | Arquivam e apagam objetos automaticamente, segundo uma agenda |

**Replication x Object copy**

| | Replication policy | Object copy |
|---|---|---|
| Como acontece | Automática e contínua: novos objetos são replicados | Pontual: você copia quando quer |
| Destino | Outro bucket, mesma região ou outra | Outro bucket, mesma região ou outra |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Com esses recursos, o backup do lab fica bem mais robusto. Uma combinação possível:
- Versionamento: se um script de backup com bug sobrescrever um arquivo bom, a versão anterior continua lá.
- Retention rule: protege os backups contra exclusão, até por você mesmo ou por alguém que invadir a VM. É a defesa clássica contra ransomware: o atacante criptografa o servidor e tenta apagar os backups, mas não consegue.
- Lifecycle policy: apaga os backups antigos, para não estourar a cota gratuita.
- Replicação para Vinhedo: protege contra um problema no AD único de São Paulo (aula 15.4).

Atenção ao custo: versionamento e replicação multiplicam o espaço ocupado, e a cota gratuita é limitada. No lab, comece só com versionamento e lifecycle.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Nomes são case sensitive.
- Não há buckets aninhados.
- Objetos não podem ser editados nem receber append, só substituídos.
- Versionamento = guarda as versões anteriores.
- PAR = acesso sem credenciais próprias.
- Retention rules = imutabilidade para governança, compliance e exigências legais.
- Replicação = automática, para a mesma região ou outra. Object copy = sob demanda.
- Security zone = buckets precisam ser privados.
- Lifecycle policies = arquivar e apagar automaticamente.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Os nomes de buckets e objetos diferenciam maiúsculas de minúsculas?
2. Dá para editar parte de um objeto ou adicionar dados no fim dele? O que dá para fazer?
3. Para que servem as retention rules, e em que tipo de cenário elas são usadas?
4. Qual é a diferença entre uma replication policy e o object copy?
5. O que uma security zone exige dos buckets?
6. Para que serve uma pre-authenticated request?
## Referências
- Documentação oficial da OCI: link da página relacionada
