# Módulo 01 · Aula 1 — OCI IAM (Identity and Access Management)

> 📅 Data: 2026-12-06 · ⏱️ Duração: 09 min

## Resumo em 3 linhas
 É um serviço nativo do ambiente OCI que traz recursos de Identidade e gerenciamento de acesso 
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Autenticação (AuthN) | AuthN é responsavel pela autenticação do usuario se ele realmente é quem diz ser, e é feita por meio de usuario/senha, usuario sem senha, auetnticação MFA |
| Autorização (AuthZ) | AuthZ é responsavel por ditar quem tem acesso ao que, por meio de permissões herdadas dos grupos que o usuario faz parte| 

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
 
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 Ele aparece em todos os usuarios e grupos pois é um serviço muito importante da tenancy
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
 Muito comum confundir atribuiçôes do AuthN e do AuthZ
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
❓ Perguntas de revisão
Qual é a diferença entre autenticação e autorização? Dê um exemplo do seu dia a dia.
Se uma VM precisa acessar o Object Storage, por que o instance principal é melhor do que guardar uma chave de API nela?
Qual é a diferença entre um domínio de identidade e um compartimento?
Um usuário novo, sem nenhuma política, consegue criar uma VM? Por quê?
Na sua tenancy, a quem você daria a permissão de gerenciar a rede: a um usuário ou a um grupo? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada