# Módulo 15 · Aula 02 — Visão geral do Object Storage

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O Object Storage é o armazenamento da OCI para dados não estruturados (imagens, vídeos, logs, backups): capacidade ilimitada, alta durabilidade e acesso pela internet ou, de forma privada, pela VCN com um service gateway. Cada objeto pode ter de 0 bytes a 10 TiB. Ele é regional e tem três tiers de armazenamento, com custos diferentes conforme a frequência de acesso.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Características**
- Durável, escalável, seguro, barato, de escala de internet e de alto desempenho
- Disponibilidade projetada de 99,9%
- Capacidade ilimitada
- Milhares de buckets por conta, e cada bucket com um número ilimitado de objetos
- Tamanho de um objeto: de 0 bytes a 10 TiB (1 TiB ≈ 1,1 TB)

**Acesso**
- Serviço regional, acessado de qualquer lugar pelos endpoints do Object Storage
- Acesso privado a partir de uma VCN com um service gateway: uma VM numa subnet privada alcança os endpoints públicos do Object Storage usando IPs privados, sem passar pela internet

**Os 3 tiers**

| Tier | Uso |
|---|---|
| Standard | Dados acessados com frequência |
| Infrequent Access | Dados acessados raramente |
| Archive | Arquivamento de longo prazo |

- Object Storage = dados não estruturados do dia a dia. Archive Storage = arquivamento de longo prazo

**Casos de uso**
- Repositório de conteúdo durável e disponível (dados, imagens, logs, vídeos)
- Logs de aplicações, para análise e troubleshooting
- Dados não estruturados e semiestruturados
- Repositório principal de big data
- Preservação de dados por longos períodos
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Na aula 14.13 vimos que o rótulo "All Services" do service gateway serve para o OS Management Hub. Para o backup no Object Storage, basta o rótulo "OCI <região> Object Storage" (o "All" também funciona, mas libera mais do que você precisa: menor privilégio).

O seu lab também tem armazenamento no Always Free: uma cota de Object Storage gratuita, somando os três tiers (pelo que eu sei, 20 GB no total, mais um limite mensal de requisições à API). Confira a cota atual na página do Always Free antes de montar o backup, para escolher o que vale guardar lá (configurações e dados do GPS, sim; os tiles inteiros do mapa, talvez não).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Tamanho máximo de um objeto: 10 TiB. Mínimo: 0 bytes.
- Capacidade ilimitada. Objetos ilimitados por bucket.
- Disponibilidade projetada: 99,9%.
- Object Storage é regional.
- Acesso privado a partir de uma VCN: service gateway.
- 3 tiers: Standard, Infrequent Access e Archive.
- Feito para dados não estruturados.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é o tamanho máximo de um objeto no Object Storage? E o mínimo?
2. Qual é a disponibilidade projetada do serviço?
3. O Object Storage é um serviço regional ou de AD?
4. Como uma VM numa subnet privada acessa o Object Storage sem passar pela internet?
5. Quais são os três tiers de armazenamento?
6. Cite três casos de uso do Object Storage.
## Referências
- Documentação oficial da OCI: link da página relacionada
