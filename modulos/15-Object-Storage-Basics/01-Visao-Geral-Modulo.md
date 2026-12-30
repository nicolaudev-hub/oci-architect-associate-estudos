# Módulo 15 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-30 · ⏱️ Duração: 1 min

## Resumo em 3 linhas
O módulo 15 apresenta o Object Storage, o serviço de armazenamento de objetos da OCI (arquivos de qualquer tipo, guardados em buckets). O caminho do módulo: o que é o serviço, como criar buckets (pelo console, pelo Cloud Shell e pela OCI CLI), as características (tiers de armazenamento, auto-tiering e lifecycle management) e o multipart upload, para enviar arquivos grandes em partes.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Mapa do módulo**
- Visão geral: o que é o Object Storage, os seus recursos e características
- Buckets: criação por console, Cloud Shell e OCI CLI. Upload, acesso aos objetos e visibilidade (público ou privado)
- Multipart upload: enviar um arquivo grande em partes
- Tiers: classes de armazenamento com custos diferentes, conforme a frequência de acesso
- Auto-tiering: a OCI muda o tier dos objetos sozinha
- Lifecycle management: regras que mudam o tier ou apagam objetos automaticamente

**Os três tipos de armazenamento (para situar)**

| Tipo | Como os dados ficam | Exemplo na OCI |
|---|---|---|
| Bloco | Um disco anexado a uma instância | Block Volume e boot volume |
| Arquivo | Pastas compartilhadas pela rede (NFS) | File Storage |
| Objeto | Arquivos + metadados num bucket, acessados por API ou HTTP | Object Storage |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Este módulo é a base de um item pendente do seu lab: o backup com service gateway + dynamic group. A ideia é a A1 enviar os backups (do GPS, das configurações do Grafana etc.) para um bucket, sem passar pela internet e sem guardar chave de API na VM. Até o fim do módulo, você vai ter tudo o que precisa para montar isso.

E você já usou o Object Storage sem perceber: na demo do BYOI (13.12), a imagem precisou ir para um bucket antes de ser importada.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O Object Storage guarda objetos dentro de buckets.
- Os buckets podem ser criados pelo console, pela OCI CLI ou pelo Cloud Shell.
- Tiers, auto-tiering e lifecycle management são temas de prova clássicos.
- Multipart upload = upload de arquivos grandes em partes.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde os objetos ficam guardados no Object Storage?
2. De que três formas o módulo vai mostrar a criação de um bucket?
3. Qual é a diferença entre armazenamento de bloco, de arquivo e de objeto?
4. Para que serve o multipart upload?
## Referências
- Documentação oficial da OCI: link da página relacionada
