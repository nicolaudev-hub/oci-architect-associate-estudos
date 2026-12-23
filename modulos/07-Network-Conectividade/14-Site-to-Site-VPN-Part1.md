# Módulo 07 · Aula 14 — Site-to-Site VPN - Parte 1

> 📅 Data: 2026-12-22 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A VPN Site-to-Site cria uma conexão IPSec criptografada entre a rede on-premises e a VCN, passando pela internet. De um lado fica o CPE (o equipamento da empresa), do outro o DRG, e cada conexão vem com 2 túneis para redundância. É barata, rápida de montar e criptografada, mas depende da internet.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Nomes antigos:** VPN Connect e IPSec VPN são nomes antigos do mesmo serviço.

**A arquitetura**

    On-premises                                     OCI (região)
    CPE ══ túnel 1 ══╗                       ╔══ DRG ── VCN
        ══ túnel 2 ══╩══ internet (IPSec) ══╝

**IPSec:** os pacotes são criptografados antes de sair e descriptografados ao chegar. O tráfego passa pela internet pública, mas protegido.

**Header × payload**
- Header = o "envelope" (IP de origem, IP de destino...)
- Payload = o "conteúdo" (os dados)

**Os dois modos do IPSec**

| Modo | O que criptografa | Na OCI |
|---|---|---|
| Transport | Só o payload (o header fica intacto) | ❌ |
| Tunnel | O pacote inteiro (header + payload) | ✅ suportado |

**Vantagens**
- Custo baixo: usa a internet, sem precisar de linha dedicada
- Rápida de configurar: boa para POC
- Criptografada

**Redundância e roteamento**
- Cada conexão IPSec tem 2 túneis redundantes
- Tipos de roteamento: estático, dinâmico (BGP) ou policy-based
- O roteamento é configurado por túnel, e a Oracle recomenda usar o mesmo tipo nos dois túneis

**Os componentes**

| Componente | O que é |
|---|---|
| CPE (Customer Premises Equipment) | O equipamento do lado on-premises (hardware ou software), com IP público |
| Objeto CPE | A representação virtual desse equipamento, criada do lado da OCI |
| DRG | O roteador do lado da OCI, ligado à VCN |
| Conexão IPSec | Liga o objeto CPE ao DRG. É ela que representa a VPN Site-to-Site |
| Túnel | Cada conexão tem 2. Cada túnel tem as suas informações de configuração: o IP público do lado Oracle e um shared secret (a senha compartilhada) |

**Limites e detalhes**
- O IP público de um CPE pode ter até 8 conexões IPSec
- Para configurar o equipamento no on-premises, você usa as informações de cada túnel (IP público da Oracle + shared secret)
- CPE atrás de NAT: por padrão a Oracle usa o IP público do CPE como identificador IKE. Se o CPE estiver atrás de um NAT, é preciso mudar o identificador IKE do CPE para o IP privado dele
- IKE (Internet Key Exchange): a OCI suporta IKEv1 e IKEv2
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Você já mexeu com as duas "famílias" de VPN: tentou o OpenVPN na vnic-davizao e usa o Tailscale (WireGuard) hoje. O IPSec é uma terceira, a mais comum entre empresas e nuvens, porque quase todo firewall e roteador corporativo já fala IPSec.

O caso do "CPE atrás de NAT" é parecido com o da sua casa: o seu PC fica atrás do roteador, que faz NAT, e o IP que a internet vê é o do roteador, não o do PC. O Tailscale resolve isso sozinho (NAT traversal). No IPSec, você precisa ajustar o identificador IKE manualmente.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- VPN Connect e IPSec VPN = nomes antigos da VPN Site-to-Site.
- A OCI suporta o modo túnel, que criptografa o pacote inteiro.
- 2 túneis por conexão, para redundância.
- Roteamento: estático, BGP ou policy-based, configurado por túnel. Recomendação: o mesmo tipo nos dois.
- Objeto CPE = a representação virtual do equipamento on-premises dentro da OCI.
- Até 8 conexões IPSec por IP público de CPE.
- Cada túnel tem IP público da Oracle + shared secret.
- CPE atrás de NAT → mudar o identificador IKE para o IP privado do CPE.
- IKEv1 e IKEv2 são suportados.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre os modos transport e tunnel do IPSec? Qual a OCI suporta?
2. Quantos túneis tem cada conexão IPSec, e por quê?
3. Qual é a diferença entre o CPE e o objeto CPE?
4. Que informações cada túnel fornece para configurar o equipamento on-premises?
5. O que é preciso ajustar quando o CPE está atrás de um NAT?
## Referências
- Documentação oficial da OCI: link da página relacionada
