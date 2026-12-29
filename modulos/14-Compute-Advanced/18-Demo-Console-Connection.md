# Módulo 14 · Aula 18 — Demo: Console Connection

> 📅 Data: 2026-12-29 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A demo usa a console connection de três jeitos: pelo Cloud Shell, por uma conexão local na serial console (SSH pelo terminal) e por VNC (interface gráfica, com túnel na porta 5900). Pela console, dá para acompanhar o desligamento e o boot, entrar na BIOS e no menu do GRUB e fazer login, desde que o usuário tenha senha. O opc não vem com senha.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Onde fica:** Instância → aba OS Management → Console connection

**1. Pelo Cloud Shell (Launch Cloud Shell connection)**
- O Cloud Shell roda sozinho os comandos de conexão → Enter → aparece o prompt de login
- ⚠️ O opc não tem senha, então foi preciso criar uma antes (por SSH):

    sudo passwd opc

- Login com opc + senha ✅
- Reiniciar a instância → a console mostra o desligamento e o boot
- Tecla Delete logo no início → BIOS/UEFI → Boot Manager
- Setas durante o boot → menu do GRUB

**2. Uma conexão por vez**
- Com a conexão do Cloud Shell ativa, não dá para criar a local: cada instância tem uma console connection de cada vez
- Ao sair do Cloud Shell, a conexão é apagada. Se não for, Actions → Delete

**3. Conexão local pela serial console**
- Create local connection → enviar a sua chave pública (ou gerar uma nova) → status Active
- Actions → "Copy serial console connection for Linux/Mac" → colar no terminal
- Ajustar o comando: adicionar o -i com o caminho da chave privada nos dois lugares (no começo e dentro do ProxyCommand)
- Aceitar a fingerprint (é da máquina que fornece a conexão serial, não da instância) → login com opc + senha
- ⚠️ exit sai da sessão do Linux, mas não da console. Para sair da conexão serial, digite ~. (til e ponto)

**4. VNC**
- Actions → "Copy VNC connection for Linux/Mac" → o comando cria um túnel SSH na porta 5900
- Ajustar o caminho da chave (igual à serial) → Enter → o terminal fica parado (é o túnel)
- Abrir um cliente VNC (a demo usou o TigerVNC) → localhost:5900 → tela da instância → login com opc + senha  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Uma dica de prevenção para as suas VMs: crie a senha do usuário principal agora (no Ubuntu, o usuário é ubuntu), enquanto o SSH funciona, e guarde no seu Bitwarden pessoal. Se um dia você se trancar fora, a console é a saída, mas sem senha ela só te mostra o prompt de login.

Criar a senha não abre o SSH para login por senha: no Ubuntu da OCI, o SSH continua aceitando só chave, porque o PasswordAuthentication fica desligado no sshd_config. Vale conferir:

    sudo sshd -T | grep passwordauthentication

O esperado é "passwordauthentication no".

E o ~. é um atalho do próprio SSH, útil em qualquer sessão travada, não só na console da OCI.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A console connection fica na aba OS Management da instância.
- Só pode existir uma console connection por instância de cada vez.
- O opc não tem senha por padrão. Para logar pela console, crie uma antes (sudo passwd opc).
- Conexão local = enviar uma chave pública. O comando copiado precisa do caminho da chave privada.
- Sair da serial console: ~. (exit não basta).
- VNC = túnel SSH na porta 5900 + cliente VNC em localhost:5900.
- Pela console dá para ver o boot, entrar na BIOS (Delete) e no GRUB.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que a demo precisou criar uma senha para o opc?
2. Quantas console connections uma instância pode ter ao mesmo tempo?
3. Como sair de uma conexão de serial console sem fechar o terminal?
4. Que porta o túnel do VNC usa, e onde o cliente VNC se conecta?
5. O que dá para acessar pela console durante o boot?
6. Ao criar a conexão local, que chave você envia e que chave usa no comando?
## Referências
- Documentação oficial da OCI: link da página relacionada
