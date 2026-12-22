# Módulo 07 · Aula 02 — Opções de conectividade da VCN

> 📅 Data: 2026-12-22 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A aula apresenta o mapa de todas as conexões possíveis de uma VCN: com outras VCNs (na mesma região ou em outras) e com a rede on-premises (internet pública, VPN ou FastConnect). Cada opção troca custo, segurança e desempenho de um jeito diferente.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **VCN ↔ VCN**

| Cenário | Nome | Como configurar |
|---|---|---|
| Mesma região | Local Peering | LPG (um em cada VCN) ou DRG (as duas VCNs ligadas a um único DRG) |
| Regiões diferentes | Remote Peering | DRG |

Depois do peering, é preciso adicionar as regras nas route tables. O peering cria o "cano", mas a rota diz que o tráfego deve passar por ele.

**VCN ↔ On-premises: as 3 opções**

| | Internet pública | VPN Site-to-Site | FastConnect |
|---|---|---|---|
| Caminho | Internet, via IGW/NAT | Internet, num túnel IPsec | Conexão dedicada, privada |
| Criptografia | Não (só a da aplicação, se houver) | Sim | Segura |
| Desempenho | Sem garantia | Sem garantia de throughput | Baixa latência, até 100 Gbps, consistente |
| Custo | — | Gratuito (gerenciado pela OCI) | Paga a porta por hora, sem custo de egress |
| Uso típico | SaaS, testes | POC, conexões iniciais | Aplicações críticas e sensíveis à latência, compliance |

  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O Tailscale é, no fundo, uma VPN criptografada que passa pela internet (usa WireGuard), a mesma categoria da VPN Site-to-Site. A diferença é que o Tailscale é uma malha (mesh) entre dispositivos, enquanto a VPN Site-to-Site liga uma rede inteira a outra, passando pelo DRG do lado da OCI e pelo CPE do lado do cliente.

Em entrevista: "por que não usar VPN para uma aplicação crítica?" → porque ela depende da internet, então não há garantia de latência nem de banda. Para isso existe o FastConnect.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Local peering → LPG ou DRG. Remote peering → DRG.
- Com DRG, um único DRG substitui dois LPGs no local peering.
- Peering sem regra na route table = nada funciona.
- VPN Site-to-Site: IPsec, criptografada, pela internet, sem garantia de throughput e gratuita.
- FastConnect: dedicada, até 100 Gbps, sem cobrança de egress, paga por hora de porta.
- "Aplicação crítica com baixa latência e banda alta" → FastConnect. "POC barato e rápido" → VPN.
- A transcrição se contradiz um pouco sobre POC (cita a internet pública e a VPN). Na prova, a associação mais comum é VPN = POC/início e internet pública = SaaS.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as duas formas de fazer local peering? E a única forma de fazer remote peering?
2. O que mais é preciso configurar depois de criar o peering?
3. Compare VPN Site-to-Site e FastConnect quanto a caminho, criptografia, desempenho e custo.
4. Qual opção você recomendaria para uma aplicação de missão crítica sensível à latência? E para uma POC?
5. O que você paga no FastConnect? E o que não paga?
## Referências
- Documentação oficial da OCI: link da página relacionada
