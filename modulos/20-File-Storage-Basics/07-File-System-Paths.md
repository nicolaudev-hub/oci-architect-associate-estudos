# Módulo 20 · Aula 07 — File System Paths

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O File Storage usa três tipos de caminho, e cada um vive num lugar diferente. O export path fica no mount target e identifica o file system (não pode ser editado depois). O mount point path fica na instância cliente: é a pasta local onde o file system é montado. O file system path fica dentro do file system: são as pastas e arquivos que você cria lá, incluindo a pasta especial .snapshot, onde aparecem os snapshots.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Os 3 tipos de caminho**

| Caminho | Onde fica | O que é | Exemplo |
|---|---|---|---|
| Export path | No mount target | Identifica unicamente o file system dentro do mount target. Usado no comando de montagem | /fs-export |
| Mount point path | Na instância cliente | A pasta local onde o file system remoto é montado | /mnt/mountpointA |
| File system path | Dentro do file system | As pastas e arquivos com o conteúdo do file system | /projetos/relatorio.txt |

**Exemplo juntando os três**

    sudo mount 10.0.0.6:/fs-export /mnt/mountpointA
                       └ export path   └ mount point path

    ls /mnt/mountpointA/projetos/relatorio.txt
                        └ file system path

**Regras**
- Até 100 file systems por mount target (cada um com o seu export path)
- O export path não tem relação com nenhum caminho dentro do file system nem na instância cliente
- ⚠️ O export path não pode ser editado depois que o export é criado
- Os snapshots ficam acessíveis no file system path .snapshot/<nome-do-snapshot>, na raiz do file system (ex.: .snapshot/April22)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O .snapshot é uma ideia muito prática: o usuário pode recuperar sozinho um arquivo apagado, sem precisar de ninguém da infra. É só entrar em /mnt/<ponto-de-montagem>/.snapshot/<nome>/ e copiar o arquivo de volta. Muitos servidores de arquivos corporativos (NetApp, por exemplo) funcionam assim, e isso reduz bastante os chamados de "apaguei um arquivo sem querer" no suporte.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Três caminhos: export path, mount point path e file system path.
- Export path: no mount target, único por file system, não editável depois de criado.
- Até 100 file systems por mount target.
- Mount point path: a pasta local na instância.
- File system path: dentro do file system.
- Snapshots: na raiz do file system, em .snapshot/<nome>.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os três tipos de caminho do File Storage, e onde cada um fica?
2. Quantos file systems um mount target pode ter?
3. Dá para editar um export path depois de criado?
4. Num comando mount 10.0.0.6:/dados /mnt/dados, qual é o export path e qual é o mount point path?
5. Onde ficam os snapshots de um file system, e como acessá-los?
## Referências
- Documentação oficial da OCI: link da página relacionada
