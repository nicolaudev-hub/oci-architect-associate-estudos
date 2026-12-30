# Módulo 15 · Aula 05 — Demo: criar um bucket (Console, Cloud Shell, OCI CLI)

> 📅 Data: 2026-12-30 · ⏱️ Duração: 17 min

## Resumo em 3 linhas
A demo cria o mesmo tipo de recurso, um bucket, de três formas: pelo console, pelo Cloud Shell (que já tem a OCI CLI instalada e autenticada) e pela OCI CLI instalada numa estação Linux, que exige uma chave de API e o arquivo ~/.oci/config. A principal decisão na criação é o default storage tier (Standard ou Archive), que não pode ser mudado depois.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Pelo console:** Storage → Object Storage & Archive Storage → Buckets
- Escolha o compartment na tela da lista: a janela de criação não tem esse campo (depois dá para mover o bucket)
- Create bucket → nome: demo-aa-console
- Default storage tier: Standard ou Archive. ⚠️ Vale para todos os objetos do bucket e não pode ser mudado depois. Com Archive, o auto-tiering não fica disponível
- Recursos opcionais (cada um tem demo própria): auto-tiering, versionamento, eventos etc.
- Criptografia: chave gerenciada pela Oracle ou pelo cliente
- Tags e resource logging → Create

**2. Pelo Cloud Shell:** Developer tools → Cloud Shell
- Já vem autenticado (herda o login do console)
- Modo interativo, que completa os parâmetros com Tab e mostra listas:

    oci -i
    oci os bucket create --compartment-id <OCID> --name demo-aa-cloudshell --namespace <namespace>

- Onde achar o namespace: ícone do perfil → Tenancy → Object storage namespace (ou o comando oci os ns get)

**3. Pela OCI CLI na sua máquina**

a) Gerar uma chave de API para o usuário: Perfil → usuário → Tokens and keys → Add API key → Generate API key pair → baixar a chave privada (e a pública) → Add → copiar a prévia do arquivo de configuração

b) Criar o arquivo de configuração:

    vim ~/.oci/config        # colar a prévia e ajustar o key_file
    mv <arquivo-baixado>.pem ~/.ssh/demoadmin.pem
    chmod 600 ~/.ssh/demoadmin.pem ~/.oci/config

c) Instalar a CLI num ambiente virtual do Python:

    python -m venv oracle-cli
    source oracle-cli/bin/activate
    pip install --upgrade pip
    pip install oci-cli

d) Testar e criar o bucket:

    oci os ns get
    oci os bucket create --compartment-id <OCID> --name demo-aa-ocicli --namespace <namespace>

- Documentação: Help → Browse documentation → Developer Guide → Working with the CLI. Sempre confira as instruções atuais antes de instalar

**As 3 formas**

| Forma | Autenticação | Instalação |
|---|---|---|
| Console | O seu login | Nenhuma |
| Cloud Shell | Herda o login do console | A CLI já vem instalada |
| CLI local | Chave de API + ~/.oci/config | Instalar a CLI (Python/pip, ou o instalador) |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
A OCI CLI é uma ferramenta básica de DevOps: é com ela (e com o Terraform depois) que você vai automatizar a OCI em vez de clicar no console. E o ~/.oci/config é exatamente o tipo de arquivo que nunca pode ir para um repositório, porque, junto com a chave .pem, dá acesso à sua conta.

Três cuidados práticos:
- Instale a CLI no Debian, não no PC do trabalho (é uma credencial pessoal da sua conta OCI).
- Adicione ao .gitignore global: .oci/, *.pem e config.
- Para os scripts de backup dentro da A1, a melhor opção não é uma chave de API: é o instance principal (dynamic group + policy), em que a VM se autentica sozinha, sem nenhuma chave guardada no servidor. Na CLI, isso é feito com a opção --auth instance_principal.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O default storage tier do bucket é Standard ou Archive, e não pode ser mudado depois.
- Com o tier Archive, não há auto-tiering.
- O compartment é escolhido na lista de buckets, não na janela de criação. O bucket pode ser movido depois.
- O Cloud Shell já vem com a CLI autenticada.
- A CLI local usa uma chave de API por usuário, configurada no ~/.oci/config.
- oci os = Object Storage. oci os ns get mostra o namespace.
- Nome do bucket: a demo diz "único no namespace", mas, pela aula 15.3, o mesmo nome pode existir em regiões diferentes. Na prova: único por região, dentro da tenancy.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as opções de default storage tier de um bucket? Dá para mudar depois?
2. Por que o Cloud Shell não precisa de configuração de autenticação?
3. O que a OCI CLI local precisa para se autenticar?
4. Que comando mostra o namespace da tenancy?
5. Por que a demo usou chmod no arquivo de chave e no config?
6. Para um script de backup rodando dentro de uma VM, qual seria a forma de autenticação mais segura?
## Referências
- Documentação oficial da OCI: link da página relacionada
