# Módulo 14 · Aula 16 — Demo: Run Command

> 📅 Data: 2026-12-29 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A demo mostra tudo o que o Run Command precisa para funcionar: o plugin ativo, o usuário do agente com permissão de sudo dentro da VM, um dynamic group com a instância e uma policy que permite a esse grupo executar comandos. Depois, roda um comando simples pelo console e lê a saída, sem SSH.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Conferir o plugin:** Instância → aba Management → Oracle Cloud Agent → Compute Instance Run Command → enabled e running

**2. Dar sudo ao usuário do agente (dentro da VM)**
- O agente roda os comandos como o usuário ocarun
- Criar um arquivo de sudoers para ele e validar a sintaxe:

    sudo vim /etc/sudoers.d/101-oracle-cloud-agent-run-command
    # conteúdo (algo como): ocarun ALL=(ALL) NOPASSWD:ALL
    sudo visudo -cf /etc/sudoers.d/101-oracle-cloud-agent-run-command

- O visudo -cf confere a sintaxe do arquivo antes que um erro quebre o sudo da máquina

**3. Criar o dynamic group:** Identity & Security → Domains → domínio → Dynamic groups → Create
- Nome: RunCommandDynamicGroup
- Regra: Match instances with instance OCID → colar o OCID da instância

**4. Criar a policy:** Policies → Create → run-command-policy → editor manual. Na forma, algo como:

    Allow dynamic-group RunCommandDynamicGroup to use instance-agent-command-execution-family in compartment <compartment> where request.instance.id = target.instance.id

- Como a instância foi criada antes do grupo e da policy, o aviso de requisitos do plugin pode levar até 30 minutos para sumir

**5. Criar o comando:** Instância → Management → Run command → Create command
- Nome: agent-command-demo
- Timeout: se o comando não terminar nesse tempo, retorna falha
- Script: uma ou várias linhas (cat /etc/*release), ou importado de um arquivo, de um bucket ou de uma URL do Object Storage
- Saída: texto no console, ou num bucket ou URL do Object Storage
- Create command → status Accepted

**6. Ver o resultado**
- Em cerca de 1 minuto, o agente busca o comando e executa
- Actions → View command details → exit code 0 (sucesso), tempo de execução (5 ms) e a saída

**Permissões extras (quando não for admin)**

| Para quem | Para quê |
|---|---|
| Grupo de usuários | Criar e gerenciar comandos (algo como manage instance-agent-command-family) |
| Dynamic group das instâncias | Ler e gravar no Object Storage, se o script ou a saída ficarem lá |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare na permissão dada: ocarun ALL=(ALL) NOPASSWD:ALL dá root sem senha. Isso quer dizer que quem tem permissão de criar comandos no Run Command tem, na prática, root em todas as instâncias do dynamic group. É por isso que a policy de usuários (manage instance-agent-command-family) deve ir só para quem é realmente administrador. Isso é um bom ponto de Blue Team: revisar quem tem essa permissão.

E o visudo -cf é um hábito de ouro: um erro de sintaxe num arquivo do sudoers pode deixar você sem sudo. No Linux, sempre valide antes.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Requisitos: plugin ativo + dynamic group com a instância + policy de execução para o dynamic group.
- Para comandos com privilégio, o usuário do agente (ocarun) precisa de sudo.
- A permissão do dynamic group é para executar. A dos usuários é para criar e gerenciar os comandos.
- Se a policy for criada depois da instância, o plugin pode levar até 30 minutos para reconhecer.
- Script e saída podem ficar no Object Storage, o que exige permissões extras.
- O agente busca o comando (em cerca de 1 minuto): a VM não recebe conexões de entrada.
- Exit code 0 = sucesso.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os requisitos para o Run Command funcionar numa instância?
2. Por que foi preciso editar o sudoers dentro da VM? Qual usuário recebeu a permissão?
3. Para que serve o visudo -cf?
4. Por que o aviso do plugin pode demorar até 30 minutos para sumir?
5. Onde o script e a saída podem ficar, além do console?
6. Do ponto de vista de segurança, por que a permissão de criar comandos deve ser restrita?
## Referências
- Documentação oficial da OCI: link da página relacionada
