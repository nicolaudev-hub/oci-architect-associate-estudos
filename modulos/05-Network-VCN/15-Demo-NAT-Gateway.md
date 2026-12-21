# Módulo 05 · Aula 15 — Demo NAT Gateway

> 📅 Data: 2026-12-20 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo cria o NAT Gateway, liga-o à route table da subnet privada e mostra dois conceitos na prática: sem regra correspondente o pacote é descartado, e a internet enxerga o IP do NAT, não o da instância.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  1. Criar o NAT Gateway

VCN → Gateways → NAT Gateways → Create → nome demoNGW01
IP efêmero (veja a diferença para o reservado logo abaixo)
Depois de criado, o IP público do NAT aparece na lista.

2. Criar a regra, primeiro com um destino bem restrito

Routing → privateRT01 → Add Route Rules
Target type: NAT Gateway
Destination: 9.9.9.9/32, ou seja, um único host (a Quad9)

3. Testar

SSH na instância privada (pelo Cloud Shell)
ping 9.9.9.9 → ✅ responde
ping 1.1.1.1 → ❌ timeout

4. Corrigir

Editar a regra: trocar 9.9.9.9/32 por 0.0.0.0/0 (a internet inteira)
ping 1.1.1.1 → ✅ agora responde

5. Provar a tradução de endereço

bash
curl icanhazip.com

Retorna o IP público do NAT Gateway, e não o da instância (que nem tem IP público).  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
O teste com /32 mostra uma ideia de segurança: se um servidor privado só precisa falar com um destino específico (por exemplo, o repositório de atualizações ou uma API), você pode criar a rota só para aquele IP. Se a VM for comprometida, ela não consegue mandar dados para qualquer lugar da internet. É menor privilégio aplicado ao roteamento. 🛡️

📝 Para o checklist
markdown
- [ ] 5.15 NAT Gateway (criar NAT → rota /32 → ping ok/falha → rota 0.0.0.0/0 → curl icanhazip.com)
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Efêmero × Reservado: o detalhe novo desta demo

	Efêmero	Reservado
Ao apagar o NAT	O IP é perdido para sempre	A reserva continua, e você reutiliza o mesmo IP
/32 = um único IP. Por exemplo, 9.9.9.9/32 é só aquele host (2^(32−32) = 1 IP).
Por que o 1.1.1.1 falhou? Porque nenhuma regra correspondia a esse destino, então o pacote foi descartado. É a regra da aula 5.10 acontecendo ao vivo.
A route rule pode ser tão ampla quanto 0.0.0.0/0 ou tão restrita quanto um /32. Restringir os destinos é uma forma de controlar para onde as VMs privadas podem sair.
curl icanhazip.com mostra o IP do NAT, a prova da tradução de endereço.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
O que acontece com o IP público efêmero se você apagar o NAT Gateway? E com o reservado?
Quantos IPs um /32 representa?
Por que o ping 1.1.1.1 deu timeout com a regra 9.9.9.9/32?
O que o curl icanhazip.com mostrou na VM privada, e por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada