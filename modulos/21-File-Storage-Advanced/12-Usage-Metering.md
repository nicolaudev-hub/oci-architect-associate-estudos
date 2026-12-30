# Módulo 21 · Aula 12 — Uso e medição (metering) do file system

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
O File Storage cobra pelo espaço medido (metered bytes), atualizado a cada hora. Então uma mudança pode levar até uma hora para aparecer no valor cobrado. Dentro da instância, o df mostra exatamente esse valor medido, enquanto o du pode mostrar bem mais. Snapshots e clones só começam a custar quando os dados passam a ser diferentes dos originais: o snapshot é cobrado pelas diferenças, e o clone, pelos metadados e pelas suas próprias mudanças.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como o uso é medido**
- O uso medido vem do valor metered bytes da API
- Atualizado a cada hora: uma mudança pode levar até 1 hora para aparecer

**df x du**

| Comando | O que mostra | Bate com o valor cobrado? |
|---|---|---|
| df | O espaço medido do file system | ✅ Sim, igual ao metered bytes |
| du | O espaço usado por uma árvore de diretórios | ❌ Pode ser bem maior que o metered bytes |

- Para saber o tamanho cobrado: use o df

**Snapshots no medidor**
- O tamanho medido dos snapshots entra no metered bytes do file system ao qual pertencem
- Exemplo:

| Passo | Metered bytes |
|---|---|
| Criar o Testfilesystem e adicionar o file1 (1 GB, com metadados) | 1 GB |
| Criar um snapshot | 1 GB (ainda não há diferença) |
| Sobrescrever os primeiros 0,5 GB do file1 | 1,5 GB (1 GB do snapshot + 0,5 GB de diferença) |

**Clones no medidor**
- O custo inicial de um clone são só os metadados (ele referencia os dados do pai)
- O file system pai é cobrado pelos dados compartilhados com os clones
- O clone é cobrado pelos metadados + as suas próprias mudanças
- Exemplo:

| Momento | Testfilesystem (pai) | testclone |
|---|---|---|
| Logo depois de criar o clone | Dados + metadados | Só os metadados |
| Depois de criar um arquivo de 2 GB no clone | Os dados compartilhados com o clone | Metadados + os 2 GB novos |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O exemplo do 1,5 GB mostra um efeito importante dos snapshots: sobrescrever ou apagar arquivos não libera espaço enquanto houver um snapshot que aponta para os dados antigos. Se você apagar 100 GB de um file system que tem um snapshot, o espaço cobrado continua o mesmo, porque o snapshot ainda guarda esses dados. Para liberar de verdade, é preciso apagar o snapshot também. O mesmo vale para o versionamento do Object Storage (17.5), e é uma surpresa comum na conta da nuvem.

E a diferença entre df e du é uma pegadinha clássica de Linux, que aparece também em servidores comuns: o du soma os arquivos visíveis, enquanto o df mostra o que o sistema de arquivos realmente reporta. Num file system com snapshots ou compressão, os dois números não batem.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Uso medido atualizado a cada hora (até 1 hora de atraso).
- df = o mesmo valor do metered bytes. du pode mostrar mais.
- Snapshot: sem custo inicial. Cobrado pelas diferenças, dentro do metered bytes do file system.
- No exemplo: 1 GB + snapshot + 0,5 GB sobrescrito = 1,5 GB.
- Clone: no começo, só os metadados. Depois, metadados + as mudanças do clone.
- O pai é cobrado pelos dados compartilhados com os clones.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Com que frequência o uso medido do File Storage é atualizado?
2. Qual comando mostra o mesmo valor cobrado: df ou du?
3. Um file system com 1 GB recebe um snapshot. Depois, 0,5 GB de um arquivo é sobrescrito. Qual é o metered bytes?
4. Quanto um clone custa logo depois de ser criado?
5. Depois de criar um arquivo de 2 GB num clone, quem paga por esses 2 GB: o pai ou o clone?
6. Por que apagar arquivos de um file system com snapshots pode não reduzir o espaço cobrado?
## Referências
- Documentação oficial da OCI: link da página relacionada
