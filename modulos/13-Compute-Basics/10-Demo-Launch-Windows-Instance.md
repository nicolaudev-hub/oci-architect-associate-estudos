# Módulo 13 · Aula 10 — Demo: criar e acessar uma instância Windows

> 📅 Data: 2026-12-29 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
Criar uma instância Windows é quase igual a criar uma Linux, com três diferenças importantes: a escolha da licença do Windows, o acesso por senha (em vez de chave SSH) e a conexão por RDP (Remote Desktop), que exige liberar a porta do RDP na security list ou no NSG.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Imagem: as duas opções de licença do Windows**

| Opção | Quando usar |
|---|---|
| Additional license fee | Você não tem contrato com a Microsoft: paga a licença junto, cobrada por hora |
| Bring your own license (BYOL) | Você já tem um contrato com a Microsoft, e a instância fica mais barata |

**2. Rede:** VCN demovcn01 → subnet pública → IP público atribuído automaticamente

**3. Acesso: sem chave SSH**
- A tela de criação não pede chave SSH
- No lugar dela, a OCI gera uma senha inicial, e você é obrigado a trocá-la no primeiro login

**4. Depois de criada:** em Instance Access aparecem o IP público, o usuário (opc) e a senha inicial

**5. Liberar o RDP**
- Subnet pública → security list → Add ingress rule → tipo RDP (TCP 3389)
- A demo deixou aberto para qualquer origem, mas o instrutor avisa: em produção, restrinja

**6. Conectar**
- Um cliente de RDP (no Mac, o app agora se chama "Windows App"; no Windows, a Conexão de Área de Trabalho Remota)
- Aceitar a fingerprint no primeiro acesso → usuário opc → senha inicial (o cliente da demo não deixava colar, então foi digitada) → trocar a senha → login ✅
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
⚠️ Deixar o RDP aberto para a internet (0.0.0.0/0) é um dos erros de segurança mais explorados que existem: bots tentam senhas em servidores RDP públicos o tempo todo. Se um dia você criar uma VM Windows no lab, libere a porta 3389 só para o seu IP (/32), ou acesse pelo Tailscale, sem abrir a porta para a internet. É a mesma lógica que já aplicamos ao SSH.

Isso também conversa com o seu estágio: você administra máquinas Windows pelo Intune e Entra ID, então sabe que na empresa ninguém expõe RDP direto. O acesso remoto passa por VPN ou por um gateway.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Licença do Windows: incluída (cobrada por hora) ou BYOL (com contrato Microsoft, mais barata).
- Windows não usa chave SSH: o acesso é por senha inicial, que precisa ser trocada no primeiro login.
- A senha inicial aparece em Instance Access.
- Acesso por RDP, na porta TCP 3389, que precisa ser liberada na security list ou no NSG.
- O usuário padrão mostrado na demo é opc.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as duas opções de licença ao criar uma instância Windows? Qual é mais barata, e em que caso?
2. Como é feito o primeiro acesso a uma instância Windows, se não há chave SSH?
3. Onde aparece a senha inicial?
4. Que porta precisa ser liberada para conectar por RDP?
5. Por que não é uma boa ideia liberar o RDP para 0.0.0.0/0? Qual seria a alternativa?
## Referências
- Documentação oficial da OCI: link da página relacionada
