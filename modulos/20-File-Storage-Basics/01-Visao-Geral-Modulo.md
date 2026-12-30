# Módulo 20 · Aula 01 — Visão geral do módulo

> 📅 Data: 2026-12-30 · ⏱️ Duração: 1 min

## Resumo em 3 linhas
O módulo 20 apresenta o File Storage, o armazenamento de arquivos da OCI: um sistema de arquivos compartilhado pela rede, via NFS, que várias instâncias podem montar e usar ao mesmo tempo. O caminho do módulo: os conceitos do serviço, como criar e montar um file system e as NFS export options, que controlam quem pode acessar e com que permissões.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Mapa do módulo**

| Tema | O que vem |
|---|---|
| Conceitos | O que é um file system e as peças do serviço |
| Criar e montar | Criar o file system e montá-lo numa instância Linux |
| NFS export options | Regras de acesso: quais clientes, leitura ou escrita, permissões |
| File system paths | Os caminhos usados para montar |

**Os três tipos de armazenamento, completos**

| Tipo | Na OCI | Acesso | Várias instâncias gravando ao mesmo tempo? |
|---|---|---|---|
| Bloco | Block Volume | Disco anexado | Só com sistema de arquivos em cluster (OCFS2, 18.10) |
| Arquivo | File Storage | Pasta compartilhada pela rede (NFS) | Sim, é para isso que ele existe |
| Objeto | Object Storage | API e HTTP (URL) | Sim, mas sem montar como pasta |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O File Storage resolve de forma simples o problema que o OCFS2 resolveu de forma complexa no módulo 18: várias VMs lendo e gravando os mesmos arquivos. Em vez de montar um cluster, você monta uma pasta NFS em cada VM, e o serviço cuida da coordenação.

O NFS também é usado no mundo Linux on-premises (servidores de arquivos compartilhados), então os comandos de montagem que vêm nas demos servem para o seu trabalho no estágio também.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- File Storage = sistema de arquivos compartilhado pela rede, via NFS.
- Várias instâncias podem montar o mesmo file system.
- As NFS export options controlam quem acessa e com que permissões.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é o File Storage, e que protocolo ele usa?
2. Qual é a principal diferença entre o File Storage e o Block Volume quando várias instâncias precisam gravar nos mesmos arquivos?
3. Para que servem as NFS export options?
## Referências
- Documentação oficial da OCI: link da página relacionada
