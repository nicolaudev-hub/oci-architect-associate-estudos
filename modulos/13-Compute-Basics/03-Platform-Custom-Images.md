# Módulo 13 · Aula 03 — Platform e Custom Images

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Para criar uma instância, você escolhe um shape (o "tamanho") e uma imagem, que define o sistema operacional e os programas dela. Funciona como um modelo de HD virtual. As imagens podem vir da Oracle (prontas), de parceiros (no Marketplace) ou de você mesmo: criando uma imagem a partir de uma instância que já roda, ou importando uma imagem de fora (BYOI).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Imagem:** define o sistema operacional e os outros softwares da instância. É um modelo (template) de um HD virtual.

**As origens das imagens**

| Tipo | O que é |
|---|---|
| Platform images | Sistemas operacionais prontos, feitos para a OCI: Oracle Linux, Ubuntu, CentOS, Windows, Oracle Autonomous Linux... |
| Oracle images | Imagens e soluções corporativas da Oracle preparadas para a OCI |
| Custom images | Criadas por você a partir de uma instância que já roda na OCI |
| Partner images | Imagens de terceiros confiáveis, publicadas por parceiros no Marketplace |
| Imagens importadas (BYOI) | Uma imagem trazida de fora para a OCI, usando o recurso de custom images |

**Custom images: como funcionam**
- Ao criar a imagem, a instância desliga e fica indisponível por alguns minutos. Quando o processo termina, ela liga de novo
- As instâncias criadas a partir dessa imagem já nascem com as configurações e os programas que estavam na original

**BYOI (Bring Your Own Image)**
- Permite trazer as suas próprias versões de sistemas operacionais, desde que o hardware por baixo seja compatível
- Limite: a imagem importada pode ter no máximo 400 GB

**Imagens personalizadas de Windows**

| Tipo | O que é | Para quê |
|---|---|---|
| Generalizada | Limpa das informações específicas da instância original | Criar novas instâncias "neutras" |
| Especializada | Uma cópia exata (snapshot) do disco de uma instância num momento | Backup de uma instância |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Uma custom image da A1, depois que o GPS estiver configurado (OSRM, Java, Caddy), seria uma "imagem de ouro" (golden image): se um dia precisar recriar a instância ou subir uma segunda, ela já nasce pronta, sem refazer a instalação.

Dois cuidados:
- A criação da imagem desliga a instância por alguns minutos, então o GPS fica fora do ar nesse tempo.
- Na trilha DevOps, a forma mais moderna de chegar ao mesmo resultado é automatizar a configuração (com Docker e, mais à frente, ferramentas como o Terraform), o que substitui boa parte do uso de imagens personalizadas.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Instância = shape + imagem.
- Imagem = sistema operacional + softwares, como um modelo de HD virtual.
- 5 origens: platform, Oracle, custom, partner (Marketplace) e importada (BYOI).
- Criar uma custom image desliga a instância por alguns minutos.
- BYOI: no máximo 400 GB, e só se o hardware suportar o sistema.
- Windows: generalizada (limpa, para novas instâncias) × especializada (snapshot, para backup).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que uma imagem define numa instância?
2. Cite as 5 origens possíveis de uma imagem na OCI.
3. O que acontece com a instância quando você cria uma custom image a partir dela?
4. Qual é o tamanho máximo de uma imagem importada pelo BYOI?
5. Qual é a diferença entre uma imagem de Windows generalizada e uma especializada?
## Referências
- Documentação oficial da OCI: link da página relacionada
