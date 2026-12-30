# Módulo 21 · Aula 11 — Segurança do file system

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O File Storage tem quatro camadas de controle de acesso, cada uma respondendo a uma pergunta diferente. O IAM define quem pode criar e gerenciar os recursos na OCI. A segurança de rede define quais IPs conseguem chegar ao mount target (tudo ou nada). As NFS export options definem, por IP, o que cada cliente pode fazer em cada file system. As permissões UNIX definem o que cada usuário pode fazer nos arquivos.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **As 4 camadas**

| # | Camada | Ferramenta | Controla | Pergunta que responde |
|---|---|---|---|---|
| 1 | IAM | Policies | O que os usuários podem fazer na OCI: criar instâncias, VCNs, regras de segurança, mount targets e file systems | Quem pode criar e gerenciar os recursos? |
| 2 | Rede | Security lists e NSGs | Quais IPs ou CIDRs conseguem se conectar ao mount target | Este cliente chega ao mount target? |
| 3 | NFS export options | Export options (source, access, squash) | O acesso a cada file system, pelo IP de origem | O que este cliente pode fazer neste file system? |
| 4 | UNIX | Permissões de usuário e arquivo | O que os usuários fazem na instância: instalar aplicações, montar, criar diretórios, ler e gravar arquivos | O que este usuário pode fazer neste arquivo? |

**O detalhe da camada de rede: tudo ou nada**
- A segurança de rede libera ou bloqueia o acesso ao mount target inteiro
- Ou seja: se o cliente chega ao mount target, ele chega a todos os file systems associados a ele
- É por isso que existem as export options (camada 3): elas fazem o controle fino, por file system

**A ponte da camada 3**
- As NFS export options fazem a ligação entre a camada de rede e a camada de segurança UNIX (por exemplo, o squash remapeia os usuários UNIX, 20.6)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Essa é a ideia de defesa em profundidade: várias camadas independentes, em que a falha de uma não deixa tudo aberto. Por exemplo, se alguém errar uma regra da security list e liberar a subnet inteira, as export options ainda limitam quem grava em cada file system, e as permissões UNIX ainda limitam quem mexe em cada arquivo.

É uma ótima estrutura para responder perguntas de entrevista do tipo "como você protegeria um compartilhamento de arquivos na nuvem?": comece pelo IAM, passe pela rede, pelas regras do serviço e termine nas permissões do sistema operacional.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Quatro camadas: IAM, rede, NFS export options e UNIX.
- IAM = quem cria e gerencia os recursos na OCI.
- Rede (security lists e NSGs) = tudo ou nada, no nível do mount target.
- Export options = controle por file system, pelo IP de origem.
- UNIX = permissões de usuários e arquivos dentro da instância.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as quatro camadas de controle de acesso do File Storage?
2. O que a camada de IAM controla?
3. Por que a segurança de rede é "tudo ou nada"?
4. Qual camada permite controlar o acesso a cada file system separadamente, pelo IP do cliente?
5. O que a camada de segurança UNIX controla?
## Referências
- Documentação oficial da OCI: link da página relacionada
