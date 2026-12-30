# Módulo 17 · Aula 12 — Demo: Object Storage Logging

> 📅 Data: 2026-12-30 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
A demo ativa os logs de leitura e de escrita num bucket, gera eventos com a OCI CLI (um upload e alguns downloads) e depois os encontra no OCI Logging. Cada evento mostra o IP de quem fez a requisição, o nome do objeto e a ação (PUT na escrita, GET na leitura). É uma trilha de auditoria completa de quem mexeu no bucket.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Ativar os logs:** bucket demo-aa-ocicli → Monitoring → Logs → Read access events → Actions → Enable log
- Log group: criar um novo (os-demo-logs) ou usar um existente
- Nome do log: sugerido como <bucket>_read
- Advanced options: retenção do log (um dos valores prontos ou um personalizado)
- Repetir para Write access events, no mesmo log group

**2. Gerar eventos (pela CLI, numa instância)**

    vim logdemo.txt
    oci os object put -ns <namespace> -bn demo-aa-ocicli --file logdemo.txt
    oci os object get -ns <namespace> -bn demo-aa-ocicli --name logdemo.txt --file -
    oci os object get -ns <namespace> -bn demo-aa-ocicli --name logdemo.txt --file download.txt

- --file - (hífen): mostra o conteúdo do objeto na tela (saída padrão)
- --file download.txt: salva o objeto num arquivo local

**3. Ver os logs:** Observability & Management → Logging → Log groups → os-demo-logs → os 2 logs → Explore logs
- Ajuste o intervalo de tempo (a demo usou os últimos 30 minutos)

**O que aparece em cada evento**

| Log | Ação | Dados do evento |
|---|---|---|
| Write | PUT (o upload) | IP do cliente, nome do objeto |
| Read | GET (cada download gera um evento) | IP do cliente, caminho do objeto |

- A demo conferiu o IP com o curl icanhazip.com na instância: era o mesmo IP do log  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O curl icanhazip.com que a demo usou é um truque útil para o dia a dia: mostra o IP público com que a máquina sai para a internet. Isso ajuda a entender um ponto importante do seu lab: se a VM acessar o Object Storage pelo service gateway (sem passar pela internet), o IP que aparece no log vai ser o IP privado da VM, e não o público. É uma forma de confirmar que o tráfego realmente está passando pelo service gateway.

E repare que cada download gerou um evento separado. Num bucket muito acessado, os logs crescem rápido, então ajuste a retenção para não estourar a cota gratuita do Logging.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Os logs são ativados no bucket, em Monitoring → Logs.
- É preciso um log group (pode ser criado na hora) e um nome de log.
- A retenção do log é configurável em Advanced options.
- Read e write são logs separados, no mesmo log group ou em grupos diferentes.
- Os eventos aparecem em Logging → Log groups → Explore logs.
- Cada evento registra o IP do cliente, o objeto e a ação.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde se ativam os logs de um bucket?
2. O que é preciso escolher ao ativar um log?
3. Qual é a diferença entre oci os object get com --file - e com --file download.txt?
4. Onde ver os eventos registrados?
5. Que informações a demo encontrou num evento de escrita? E num de leitura?
6. Como a demo confirmou que o IP do log era o da instância?
## Referências
- Documentação oficial da OCI: link da página relacionada
