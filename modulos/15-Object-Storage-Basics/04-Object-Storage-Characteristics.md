# Módulo 15 · Aula 04 — Características do Object Storage

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O Object Storage é feito para não perder dados. Ele tem durabilidade de onze noves (99,999999999%), porque guarda cada objeto em três cópias, espalhadas por três ADs (ou por três fault domains, em regiões com um só AD). Além disso, tem consistência forte (uma leitura sempre devolve a versão mais recente), detecta e corrige dados corrompidos sozinho, criptografa tudo por padrão e só trafega por HTTPS.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Consistência forte**
- Uma leitura sempre devolve a cópia mais recente do que foi gravado

**Durabilidade: 11 noves (99,999999999%)**

| Tipo de região | Onde ficam as 3 cópias |
|---|---|
| Com vários ADs | Em 3 ADs diferentes |
| Com um só AD | Em 3 fault domains diferentes |

(a transcrição diz "file domains", mas são fault domains)

**Integridade dos dados**
- Monitorada com checksums
- Dados corrompidos são detectados e reparados automaticamente
- Perda de redundância (uma cópia a menos) também é detectada e corrigida, sem impacto e sem ação do cliente

**Segurança**
- Todos os dados são criptografados por padrão (em repouso)
- Integração com o IAM
- Upload e download só por endpoints SSL, via HTTPS (em trânsito)

**Escala (repetindo a 15.2)**
- Capacidade ilimitada, milhares de buckets por conta, objetos ilimitados por bucket
- Objetos de 0 bytes a 10 TiB
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Durabilidade × disponibilidade é um par confuso clássico, também em entrevistas:
- Durabilidade: a chance de o dado não ser perdido nunca (11 noves = perder 1 objeto a cada 10 milhões de anos, para cada 10 mil objetos guardados, em termos estatísticos).
- Disponibilidade: a chance de o serviço responder agora (99,9% = até uns 43 minutos fora do ar por mês).

O dado pode estar seguro (durável) e ainda assim ficar alguns minutos inacessível (indisponível).

Sobre a sua região: São Paulo tem um AD só, então as três cópias dos seus objetos ficam em três fault domains. A durabilidade continua altíssima, mas um problema que derrube o AD inteiro deixaria os dados inacessíveis por um tempo. Para backups críticos de verdade, as empresas replicam para outra região (por exemplo, Vinhedo), o que você vai ver no próximo módulo de Object Storage.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Durabilidade = 11 noves. Disponibilidade = 99,9% (aula 15.2). Não confunda!
- 3 cópias: em 3 ADs, ou em 3 fault domains se a região tiver um só AD.
- Consistência forte: a leitura sempre traz a versão mais recente.
- Checksums detectam dados corrompidos, que são reparados automaticamente.
- Criptografado por padrão + HTTPS obrigatório.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que significa dizer que o Object Storage tem consistência forte?
2. Qual é a durabilidade do Object Storage, e como ela é alcançada?
3. Onde ficam as cópias dos objetos numa região com um só AD, como São Paulo?
4. Qual é a diferença entre durabilidade e disponibilidade? Quais são os valores de cada uma no Object Storage?
5. Como o Object Storage detecta e corrige dados corrompidos?
6. Como os dados são protegidos em repouso e em trânsito?
## Referências
- Documentação oficial da OCI: link da página relacionada
