# Módulo 03 · Aula 5 — Network Sources

> 📅 Data: 2026-12-11 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Um network source é uma lista de endereços IP de origem permitidos. Usado numa condição de policy, ele funciona como um porteiro: a permissão só vale se a requisição vier de um desses IPs. Por exemplo: "este grupo só pode gerenciar recursos se estiver na rede do escritório".
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  O processo em 2 passos

1. Criar o network source            2. Usar na policy
   (lista de IPs permitidos)            (condição com o nome dele)
   ├── IPs públicos (ex.: escritório)
   └── IPs/CIDRs de uma VCN

Passo 1: criar o network source

Pode conter IPs públicos (ex.: o IP fixo do escritório) e/ou endereços de uma VCN.
Pode ter um único IP ou uma lista longa, conforme a necessidade.

Passo 2: condicionar a policy

Allow group NetAdmins to manage all-resources in tenancy
  where request.networkSource.name = 'rede-escritorio'

Mesmo tendo manage, o grupo só consegue agir se a requisição sair de um IP da lista.

2. Para que serve
Proteger recursos críticos permitindo acesso só de locais confiáveis: o escritório, alguns IPs públicos conhecidos, ou de dentro de uma VCN específica.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Uma aplicação legal: restringir um grupo do lab para que ele só faça chamadas à API de dentro da sua VCN (VCN_Davizao). Mesmo que a credencial vaze, não funcionaria a partir da máquina do atacante. É defesa em camadas: credencial + origem.
Cuidado com o seu IP de casa: internet residencial normalmente tem IP dinâmico, que muda de tempos em tempos. Se você restringir um acesso ao IP de casa, um dia ele muda e você fica trancado para fora. Network source funciona melhor com IPs fixos (escritório, VCN).
Fica tranquilo quanto ao admin: a policy padrão dos Administrators não pode ser editada, então você não consegue se trancar para fora com ela. O risco aparece em policies que você criar para outros grupos.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Variável: request.networkSource.name. É request porque é atributo de quem pede (de onde a requisição vem), não do recurso.
Fontes possíveis: IPs públicos e endereços de VCN.
Network source sozinho não faz nada. Ele só tem efeito quando é referenciado numa policy.
Compare com o que você já conhece:
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quais são os 2 passos para usar network sources?
Quais tipos de endereço um network source pode conter?
Qual variável usamos na policy para referenciar um network source?
Um usuário tem manage all-resources com a condição do network source do escritório e tenta acessar de casa. O que acontece?
Qual é a diferença entre bloquear um IP numa Security List e restringir com network source?
Por que restringir acesso ao IP da sua internet de casa pode ser arriscado?
## Referências
- Documentação oficial da OCI: link da página relacionada

## Demo: tags na prática

- **Cenário:Um auditor externo precisa consultar recursos pelo console. A demo combina duas camadas de restrição: o verb inspect (ele só pode olhar) e um network source (ele só pode olhar a partir de um IP específico).
- **Freeform x defined:**
- **Passo a passo:**
  1. Criar o network source
Identity & Security → Network Sources → Create network source

Nome: external-auditor-ip
Tipo: Public network, porque o auditor está fora da VCN
IP: o IP público da estação do auditor, com /32

Detalhes que valem anotar:

Para descobrir o IP público, o instrutor usou o site icanhazip.com. No terminal: curl icanhazip.com.
/32 = exatamente um IP. É a notação CIDR que você já conhece das VCNs: /16 é uma faixa grande, /32 é um único endereço.
Dá para adicionar ou trocar IPs depois, sem mexer na policy, porque a policy aponta para o nome do network source.

2. A policy

Allow group AA-Demo/Auditors to inspect all-resources in compartment OCI-AA-Demos
  where request.networkSource.name = 'external-auditor-ip'

3. Os testes

Teste	Resultado	Quem barrou
Ver VCNs e detalhes, do IP liberado	✅ Funcionou	(nada)
Criar uma VCN, do IP liberado	❌ Falhou	O verb inspect (só olhar)
Ver qualquer coisa, de outro IP (perfil convidado do navegador)	❌ Nada carregou	O network source

# Pontos de atenção 

Caminho no console: Identity & Security → Network Sources.

Dois tipos de origem: Public network (IPs públicos) ou VCN (endereços internos de uma VCN).

Repare no teste de outro IP: o usuário conseguiu fazer login no console, mas nada carregava. O network source na policy atua na autorização (o que ele pode fazer), e não na autenticação (se ele pode entrar). Um usuário "trancado" por network source ainda entra, só não consegue fazer nada.

Camadas se somam: verb limita o quê, compartment limita onde estão os recursos, network source limita de onde vem a requisição. É o menor privilégio em várias dimensões ao mesmo tempo.

# Na pratica 

Conexão com o meu lab e com o meu trabalho

Na Smart NX, é o mesmo conceito do Acesso Condicional do Entra ID com locais nomeados (named locations): liberar ou bloquear acesso conforme o IP de origem. A diferença é que, no Entra, dá para bloquear o próprio login, enquanto na OCI, pela policy, bloqueia-se o que a pessoa consegue fazer.
Teste rápido no Debian: rode curl icanhazip.com duas vezes em dias diferentes. Se o IP mudar, é a confirmação de que a sua internet tem IP dinâmico, e por isso ele não serviria para um network source.

# Perguntas de revisão

Em qual menu do console se criam os network sources?
O que significa colocar /32 depois do IP?
Na demo, o auditor não conseguiu criar uma VCN mesmo estando no IP certo. Por quê?
Acessando de outro IP, o auditor conseguiu fazer login? E conseguiu ver os recursos? O que isso diz sobre o papel do network source?
Por que a policy aponta para o nome do network source, e não direto para o IP?