# Módulo 14 · Aula 17 — Instance Console Connection

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
A instance console connection é o "monitor e teclado" remoto da instância. Ela mostra o que acontece durante o boot e deixa você entrar na máquina mesmo quando o SSH não funciona. É um recurso de troubleshooting, não de uso diário: serve para consertar instâncias que não ligam direito ou pararam de responder.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Duas formas de conectar**

| Opção | Como funciona |
|---|---|
| Launch Cloud Shell connection | O Cloud Shell cria automaticamente a console connection e uma chave SSH temporária |
| Conexão local | Você gera um par de chaves SSH ou envia a sua chave pública, e conecta do seu computador |

**Dois tipos de console**

| Tipo | Para quê | Como conectar | Funciona no Cloud Shell? |
|---|---|---|---|
| Serial console | Linux e sistemas em linha de comando (CLI) | Por SSH | ✅ Sim |
| VNC console | Sistemas com interface gráfica | Túnel seguro até o servidor VNC da instância + um cliente VNC | ❌ Não |

(a transcrição diz "VMC", mas é VNC, de Virtual Network Computing)

**Casos de uso**
- Editar arquivos de configuração do sistema
- Adicionar ou redefinir as chaves SSH do usuário opc
- Uma imagem importada ou personalizada que não dá boot
- Uma instância que funcionava e, de repente, parou de responder
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
A console connection é o seu "plano B" se um dia você se trancar fora de uma VM. Por exemplo, um erro no /etc/ssh/sshd_config, uma regra de firewall (iptables ou ufw) dentro da VM bloqueando a porta 22, ou uma chave SSH perdida. Ela funciona porque não passa pela rede da VCN nem pelo SSH da instância: a conexão vai pelo hypervisor, como se você estivesse olhando para a tela da máquina.

Isso deixa mais seguro aquele item pendente de fechar o SSH 0.0.0.0/0 e mexer no firewall: se algo der errado, você ainda consegue entrar.

Um detalhe para o lab: para fazer login pela serial console, o usuário precisa ter senha (o opc normalmente entra só com chave). Por isso, muita gente usa a console para entrar no modo de recuperação durante o boot.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Console connection = troubleshooting, não uso normal.
- Serial = CLI, via SSH. VNC = interface gráfica, via túnel + cliente VNC.
- O Cloud Shell só funciona com a serial console, não com a VNC.
- A integração com o Cloud Shell cria a conexão e uma chave SSH temporária automaticamente.
- Casos clássicos: redefinir a chave SSH do opc, corrigir arquivos de configuração e investigar falhas de boot.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Para que serve a instance console connection? Ela é usada no dia a dia?
2. Qual é a diferença entre a serial console e a VNC console?
3. Qual tipo de console funciona pelo Cloud Shell?
4. O que a integração com o Cloud Shell cria automaticamente?
5. Cite três situações em que você usaria uma console connection.
6. Por que a console connection funciona mesmo quando o SSH está bloqueado?
## Referências
- Documentação oficial da OCI: link da página relacionada
