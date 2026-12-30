# Módulo 15 · Aula 07 — Multipart Uploads

> 📅 Data: 2026-12-30 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
O multipart upload divide um arquivo grande em partes e as envia em paralelo, o que é mais rápido e mais resiliente: se uma parte falhar, só ela é reenviada, e não o arquivo inteiro. É recomendado para objetos maiores que 100 MiB. Pela API, você faz cada etapa à mão (criar partes, iniciar, enviar, fazer o commit). Pela CLI, basta informar o tamanho das partes, e ela faz o resto.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Vantagens**
- Upload em paralelo: mais rápido e eficiente
- Se uma parte falha, você reenvia só essa parte
- Dá para pausar o envio de partes e retomar depois

**Os números**

| Item | Valor |
|---|---|
| Recomendado a partir de | 100 MiB |
| Número máximo de partes | 10.000 |
| Tamanho mínimo de cada parte | 10 MiB |
| Tamanho máximo de cada parte | 50 GiB |

**Limpeza de uploads incompletos**
- Uma regra de lifecycle pode apagar automaticamente os multipart uploads não finalizados (uncommitted) ou com falha depois de X dias (pelo console)
- Sem isso, as partes que nunca foram finalizadas ficam ocupando espaço

**Pela API: 4 etapas**
1. Dividir o arquivo em partes (ex.: 200 MB → 10 partes de 20 MB)
2. Iniciar: CreateMultipartUpload → a OCI devolve um upload ID. O upload fica ativo até o commit ou o abort
3. Enviar as partes: UploadPart → a OCI devolve um ETag para cada parte
4. Finalizar: CommitMultipartUpload com o número e o ETag de cada parte → a OCI monta o objeto

**Pela CLI: bem mais simples**

    oci os object put -ns <namespace> -bn <bucket> --file arquivo-grande.iso --part-size 20 --parallel-upload-count 5

- Não precisa dividir o arquivo: a CLI divide conforme o --part-size
- --part-size (obrigatório): tamanho de cada parte em MiB, um número inteiro
- --parallel-upload-count (opcional): quantas partes enviar ao mesmo tempo
- Não precisa fazer o commit no fim

**API x CLI**

| | API | CLI |
|---|---|---|
| Dividir o arquivo | Você faz | A CLI faz (--part-size) |
| Commit | Obrigatório (CommitMultipartUpload) | Automático |
| Paralelismo | Você controla | --parallel-upload-count |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Um exemplo concreto: o arquivo MBTiles do mapa do Sudeste, que deve ter vários GB. Enviar pela internet num único upload é arriscado (se cair em 90%, recomeça do zero). Com multipart pela CLI, cada parte é independente.

E a regra de lifecycle para uploads incompletos é um bom hábito: num bucket com cota gratuita limitada, partes esquecidas consomem espaço sem você perceber.

Uma conta de prova rápida: com partes de 10 MiB (o mínimo) e 10.000 partes (o máximo), o maior objeto possível seria cerca de 100 GiB. Para chegar aos 10 TiB do limite de um objeto, as partes precisam ser maiores.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Use multipart para objetos maiores que 100 MiB.
- Até 10.000 partes, cada uma entre 10 MiB e 50 GiB.
- Parte com falha = reenvia só essa parte.
- Dá para pausar e retomar.
- Lifecycle policy pode apagar os uploads não finalizados.
- API: upload ID → ETag de cada parte → commit com número + ETag.
- CLI: --part-size em MiB (obrigatório, inteiro) + --parallel-upload-count (opcional), sem commit manual.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as vantagens do multipart upload?
2. A partir de que tamanho de objeto o multipart é recomendado?
3. Quais são os limites de número e de tamanho das partes?
4. Quais são as 4 etapas do multipart pela API? O que a OCI devolve em cada uma?
5. O que muda ao fazer o multipart pela CLI? Qual parâmetro é obrigatório?
6. Como evitar que uploads incompletos fiquem ocupando espaço no bucket?
## Referências
- Documentação oficial da OCI: link da página relacionada
