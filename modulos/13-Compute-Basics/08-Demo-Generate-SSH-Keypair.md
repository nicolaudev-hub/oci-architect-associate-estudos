# Módulo 13 · Aula 08 — Demo: gerar par de chaves SSH

> 📅 Data: 2026-12-29 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
A demo gera um par de chaves SSH com o comando ssh-keygen, primeiro com as opções padrão e depois escolhendo o nome, o tipo e o tamanho da chave. A chave privada fica com você, e a pública (o arquivo .pub) é a que vai para a instância. É assim que se acessa uma instância Linux da OCI com segurança.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **SSH (Secure Shell):** um protocolo para acessar outro computador remotamente, de forma segura. Ele permite administrar sistemas e transferir arquivos por redes inseguras, usando criptografia na conexão.

**Onde rodar:** a demo usou o Cloud Shell, mas os mesmos comandos funcionam no terminal do Linux, do macOS e até no PowerShell do Windows.

**1. Gerar com as opções padrão**

    ssh-keygen

- Pergunta o local (o padrão fica em ~/.ssh)
- Pergunta uma passphrase (opcional): uma senha extra que protege a chave privada
- Cria dois arquivos: a chave privada (ex.: id_rsa) e a pública (id_rsa.pub)
- Mostra a fingerprint e uma "randomart" (um desenho que representa a chave)

**2. Gerar escolhendo as opções**

    ssh-keygen -f ~/.ssh/demokey -t rsa -b 3072 -E sha256

| Opção | O que define |
|---|---|
| -f | O nome e o local do arquivo |
| -t rsa | O tipo da chave |
| -b 3072 | O tamanho da chave, em bits |
| -E sha256 | O algoritmo usado para mostrar a fingerprint |

- Esses valores são os padrões do Cloud Shell, mas cada ambiente (ou cada política de segurança) pode exigir outros

**3. Usar a chave**

    ssh -i ~/.ssh/demokey usuario@IP-ou-nome-DNS

- -i indica qual chave privada usar (necessário se não for a chave padrão)

**Várias chaves:** você pode ter várias, uma para cada ambiente  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Você já faz isso no dia a dia. Três boas práticas para conferir no seu setup:
- Nunca compartilhe a chave privada nem a coloque num repositório. Só a .pub vai para as instâncias.
- Use passphrase e o ssh-agent (ssh-add ~/.ssh/sua-chave): você digita a senha uma vez por sessão, e a chave fica protegida se o seu PC for roubado.
- Hoje o tipo mais recomendado de chave é o ed25519 (ssh-keygen -t ed25519): é mais curto e mais moderno que o RSA. Antes de trocar, confira na documentação se a OCI aceita esse tipo para a imagem que você usa.

E lembre do seu atalho: com os aliases no ~/.ssh/config (e2-prod, e2-mon, a1), você não precisa digitar o -i nem o IP toda vez.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Chave pública (.pub) → vai para a instância. Chave privada → fica só com você.
- ssh-keygen cria o par, e a passphrase é opcional.
- O local padrão é o diretório ~/.ssh.
- -t = tipo, -b = tamanho, -f = arquivo.
- ssh -i <chave> usuario@IP para acessar.
- Os mesmos comandos servem para Linux, macOS e Windows.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual chave vai para a instância: a pública ou a privada?
2. Para que serve a passphrase?
3. O que fazem as opções -t, -b e -f do ssh-keygen?
4. Como você acessa uma instância usando uma chave que não é a padrão?
5. Os comandos de SSH da demo funcionam no Windows?
## Referências
- Documentação oficial da OCI: link da página relacionada
