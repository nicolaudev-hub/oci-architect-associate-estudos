# Módulo 14 · Aula 15 — Run Command

> 📅 Data: 2026-12-29 · ⏱️ Duração: 2 min

## Resumo em 3 linhas
O Run Command executa scripts dentro de uma instância pelo console da OCI, sem SSH e sem nenhuma porta de entrada aberta. Quem recebe e executa o comando é o plugin Run Command do Oracle Cloud Agent. Serve para configurar, gerenciar e resolver problemas remotamente, até mesmo para consertar um SSH que parou de funcionar.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que é**
- Configuração, gerenciamento e troubleshooting remotos, executando scripts dentro da instância
- Funciona mesmo sem acesso SSH e sem portas de entrada abertas
- Depende do plugin Compute Instance Run Command do Oracle Cloud Agent (aula 14.9)

**Sistemas suportados (segundo a aula)**

| Suportado | Não suportado |
|---|---|
| Oracle Autonomous Linux, Oracle Linux, CentOS, Windows Server (platform images) | Ubuntu |

**Como o script roda**
- Linux: num shell bash
- Windows: como arquivo batch

**Limites de tamanho**

| Item | Limite em texto puro | Para passar do limite |
|---|---|---|
| Script enviado direto | 4 KB | Guardar o script no Object Storage |
| Saída (output) | Só o último 1 KB | Gravar a saída no Object Storage |

**Exemplos de uso**
- Automatizar tarefas, como configurar VNICs secundárias
- Resolver problemas de conectividade SSH  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
"Funciona sem portas de entrada abertas" porque a conexão sai da VM: o agente consulta a OCI de tempos em tempos para ver se há comandos novos, e não fica esperando conexões de fora. É o mesmo princípio do Tailscale e do Bastion: tráfego de saída em vez de porta aberta. Na AWS, o equivalente é o SSM Run Command.

Sobre o Ubuntu: o seu lab é todo em Ubuntu, e a documentação atual da OCI pode ter mudado o suporte desde que o curso foi gravado. Se você quiser testar, confira a aba Oracle Cloud Agent da sua VM: se o plugin Run Command aparecer e puder ser ativado, o recurso está disponível para ela. Mas, para a prova, a resposta é a do curso: Ubuntu não é suportado.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Run Command = rodar scripts sem SSH e sem portas de entrada abertas.
- Exige o plugin Run Command do Oracle Cloud Agent.
- Linux → bash. Windows → batch.
- Script em texto: até 4 KB. Saída em texto: só o último 1 KB. Para mais, use o Object Storage.
- Segundo o curso, Ubuntu não é suportado. Na prova, siga o curso.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é o Run Command, e por que ele funciona sem SSH e sem portas abertas?
2. Que plugin precisa estar ativo na instância?
3. Em que shell o script roda no Linux? E no Windows?
4. Qual é o tamanho máximo de um script enviado direto em texto? E como enviar um maior?
5. Quanto da saída aparece em texto puro? Como guardar uma saída maior?
6. Cite dois usos do Run Command.
## Referências
- Documentação oficial da OCI: link da página relacionada
