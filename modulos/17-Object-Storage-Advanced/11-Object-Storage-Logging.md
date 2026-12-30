# Módulo 17 · Aula 11 — Object Storage Logging

> 📅 Data: 2026-12-30 · ⏱️ Duração: 2 min

## Resumo em 3 linhas
O logging do Object Storage registra quem leu e quem gravou objetos num bucket, enviando esses eventos para o OCI Logging como service logs. É ativado por bucket, em duas categorias separadas: leitura (GET, LIST, HEAD) e escrita (PUT, POST, DELETE). Os logs seguem um formato baseado no Fluentd, de código aberto, e podem ser analisados e visualizados no OCI Logging Analytics.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Service logs**
- Logs gerados pelos próprios serviços da OCI, como o Object Storage
- Formato baseado no Fluentd (código aberto)
- Integração com o OCI Logging Analytics, para enriquecer e visualizar os logs

**As 2 categorias**

| Categoria | Ações registradas (request action) |
|---|---|
| Read access events | GET, LIST, HEAD |
| Write access events | PUT, POST, DELETE |

**Como ativar** (no nível do bucket)
- Bucket → Resources → Logs → ativar read e/ou write, ou
- Observability & Management → Logging → Service logs
- Em ambos: escolher um log group e dar um nome ao log  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Do ponto de vista de Blue Team, o log de escrita é o mais importante num bucket de backup: um volume anormal de DELETE é um sinal clássico de ataque (ransomware tentando apagar os backups antes de pedir o resgate). Com o log ativado, dá para criar um alarme para isso.

E o log de leitura ajuda a detectar vazamento: muitos GET num bucket que quase ninguém lê, vindos de um IP desconhecido, é suspeito.

Isso também liga com o seu trabalho de gestão de logs (Apache, PostgreSQL etc.): o Fluentd, citado na aula, é uma ferramenta de coleta de logs muito usada em DevOps, assim como o Promtail/Alloy que alimenta o Loki no stack do Grafana.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O logging do Object Storage é ativado por bucket.
- Duas categorias: read (GET, LIST, HEAD) e write (PUT, POST, DELETE).
- São service logs, num formato baseado no Fluentd.
- Ativar exige um log group + um nome de log.
- Integração com o Logging Analytics para análise e visualização.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Em que nível o logging do Object Storage é ativado?
2. Quais são as duas categorias de log, e que ações cada uma registra?
3. Em que formato os service logs são gerados?
4. O que é preciso informar ao ativar o log?
5. Do ponto de vista de segurança, que padrão nos logs de escrita indicaria um possível ataque?
## Referências
- Documentação oficial da OCI: link da página relacionada
