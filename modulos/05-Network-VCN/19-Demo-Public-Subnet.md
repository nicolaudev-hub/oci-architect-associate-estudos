# Módulo 05 · Aula 19 — Demo Public Subnet

> 📅 Data: 2026-12-20 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo cria uma subnet pública e uma instância nela, e coloca essa instância lado a lado com a privada. O ponto principal: só na subnet pública o console deixa atribuir IP público. E ter IP público ainda não basta para acessar a VM pela internet.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| 1. Criar a subnet

VCN → Subnets → Create Subnet
Nome: demo-public-subnet-01
Tipo: regional
CIDR: 10.0.2.0/24, que precisa estar dentro do CIDR da VCN
Route table: padrão
Subnet access: Public, já marcada
Security list: padrão

2. Criar a instância public01

Shape Ampere, o mesmo tipo da sua A1
Em Networking, VCN demovcn01:
Selecionando a subnet privada, a opção "Assign public IPv4" fica desabilitada (cinza)
Selecionando a subnet pública, ela fica habilitada ✅
A chave SSH pública é colada no campo indicado

3. Comparar as duas instâncias (aba Networking)

private01 → sem IP público
public01 → com IP público, mas ainda inacessível pela internet, porque falta o IGW. O IGW foi criado na demo da aula 5.13.

4. Testar a rota local

O Cloud Shell está ligado à subnet privada
SSH do Cloud Shell → private01 → SSH para public01 pelo IP privado
A conexão chegou, mas a autenticação falhou porque a chave não estava na private01. Isso prova que a rede entre as subnets funciona, graças à rota local.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Essa última distinção é ouro para troubleshooting de SSH, e você já passou por ela no Tailscale ("pediu uma senha"):

Sintoma	Significado
Timeout	A rede não chega: rota, gateway, security list ou firewall
Connection refused	A rede chega, mas nada escuta na porta
Permission denied (publickey)	A rede funciona, o problema é a chave ou o usuário

Saber ler o erro e dizer em qual camada está o problema é uma habilidade que todo time de DevOps valoriza. 🎯
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Subnet privada → a opção de IP público fica desabilitada. É a regra da aula 5.5 aplicada no console.
IP público ≠ acesso à internet. Sem IGW e sem rota, a VM continua inacessível.
Falha de autenticação ≠ falha de rede. Se o servidor pediu ou recusou a chave, a conexão de rede funcionou. O problema é de credencial, não de rota nem de firewall.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
O que acontece com a opção "Assign public IPv4" quando você escolhe uma subnet privada?
Por que a public01 tinha IP público, mas ainda não podia ser acessada pela internet?
O SSH de private01 para public01 falhou na autenticação. Isso significa que a rede está com problema? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada