# Módulo 17 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-30 · ⏱️ Duração: 1 min

## Resumo em 3 linhas
O módulo 17 aprofunda o Object Storage nos recursos de proteção, cópia, auditoria e acesso seguro aos dados: replicação, object copy, versionamento, retention rules, logging e pre-authenticated requests. As demos também mostram chaves de criptografia gerenciadas pelo cliente, automação por eventos e private endpoints.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Mapa do módulo**

| Grupo | Recursos |
|---|---|
| Cópia dos dados | Replication (automática e contínua) e object copy (pontual) |
| Proteção contra perda | Versioning (versões anteriores) e retention rules (imutabilidade) |
| Auditoria | Object Storage logging |
| Acesso seguro | Pre-authenticated requests (PARs), customer-managed keys, re-encrypt, private endpoints |
| Automação | Ações disparadas por mudanças de estado dos objetos (eventos) |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Cada recurso do módulo tem um papel no backup do lab:
- Replicação: uma cópia em Vinhedo, para o caso de o AD único de São Paulo ter um problema.
- Versionamento: desfazer um backup sobrescrito por engano.
- Retention rules: impedir que alguém (ou um ransomware) apague os backups.
- Logging: saber quem acessou ou apagou o quê.
- PAR: compartilhar um arquivo com prazo de validade, sem tornar o bucket público.
- Private endpoint: acesso ao Object Storage por um IP privado da sua VCN.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Replicação × object copy: automática × sob demanda (já visto na 15.9).
- Versionamento e retention rules protegem contra sobrescrita e exclusão.
- PAR = acesso sem credenciais próprias, a alternativa recomendada a um bucket público.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre replicação e object copy?
2. Que dois recursos do módulo protegem contra a exclusão ou a sobrescrita de objetos?
3. Para que serve uma pre-authenticated request?
## Referências
- Documentação oficial da OCI: link da página relacionada
