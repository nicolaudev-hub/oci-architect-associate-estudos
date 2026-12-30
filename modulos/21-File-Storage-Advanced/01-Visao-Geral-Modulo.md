# Módulo 21 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-30 · ⏱️ Duração: 2 min

## Resumo em 3 linhas
O módulo 21 aprofunda o File Storage nos recursos de proteção e operação dos file systems: snapshots (cópias de um momento, acessíveis pela pasta .snapshot), clones, replicação para outro lugar, criptografia (com chaves do cliente e em trânsito), segurança e a forma como o uso é medido e cobrado.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  
**Mapa do módulo**

| Tema | O que vem |
|---|---|
| Snapshots | Cópias point-in-time do file system, e como restaurar |
| Clones | Cópias de um file system |
| Criptografia | Chaves do cliente (Vault) e criptografia em trânsito (TLS) |
| Replicação | Cópia do file system para outro lugar |
| Segurança | As camadas de segurança do File Storage |
| Uso e medição | Como o espaço é medido e cobrado |

**O mesmo padrão nos três tipos de armazenamento**

| Recurso | Object Storage | Block Volume | File Storage |
|---|---|---|---|
| Cópia de um momento | Versionamento | Backup | Snapshot |
| Cópia utilizável | Object copy | Clone | Clone |
| Outra região | Replication policy | Cross-region replication | Replicação |
| Chave do cliente | ✅ | ✅ | ✅ |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare no padrão da tabela: os três serviços de armazenamento resolvem os mesmos problemas (voltar no tempo, copiar, levar para outra região, criptografar), cada um com o seu nome e as suas regras. Na prova, a pergunta costuma trocar os nomes entre serviços para confundir, como "backup" num File Storage ou "snapshot" num Object Storage. Saber qual nome pertence a qual serviço já elimina várias alternativas.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Snapshot (File Storage) ≠ backup (Block Volume): fique atento aos nomes de cada serviço.
- Os temas de clone e replicação têm equivalentes no Block Volume, mas com regras diferentes.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os temas do módulo 21?
2. Qual é o nome da "cópia de um momento" em cada serviço: Object Storage, Block Volume e File Storage?
3. Que tipos de criptografia o File Storage oferece?
## Referências
- Documentação oficial da OCI: link da página relacionada
