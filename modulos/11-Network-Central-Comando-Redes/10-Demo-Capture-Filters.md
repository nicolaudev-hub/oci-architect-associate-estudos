# Módulo 11 · Aula 10 — Demo: Capture Filters

> 📅 Data: 2026-12-28 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo cria um capture filter e o usa com flow logs para registrar o tráfego de uma VCN inteira. Primeiro, o filtro registra tudo (tráfego aceito e rejeitado). Depois, é editado para registrar só o tráfego rejeitado, o que reduz o volume de dados e foca no que interessa para investigar problemas ou ataques.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar o capture filter:** Networking → Network Command Center → Capture Filters → Create

| Campo | Valor na demo |
|---|---|
| Nome | MyCFdemos |
| Tipo de filtro | Flow logs (a outra opção é VTAP) |
| Taxa de amostragem (sampling rate) | 100% do tráfego |
| Traffic disposition | Accept e reject (os dois) |
| Ação | Include |
| Origem e destino | Opcionais (em branco = todo o tráfego). Dá para restringir até um IP único (/32) |
| Protocolo | Todos (as opções incluem TCP, UDP, ICMP e ICMPv6) |

**2. Ativar os flow logs**
- Network Command Center → Flow Logs → Enable → nome: MyFLdemo
- Log group: criado na hora (MyLGdemo)
- Capture filter: o MyCFdemos
- Enablement point (onde capturar): a VCN inteira. Também poderia ser só uma subnet ou recursos individuais
- VCN escolhida: Sydney VCN → Enable

**3. Ver os logs**
- Log group → Explore → aparecem registros de tráfego aceito e rejeitado
- Clicando na data e hora de um registro → o log completo em JSON, para investigar

**4. Mudar o filtro para "só rejeitados"**
- Capture Filters → Edit → Manage rules → traffic disposition: só reject → salvar
- Depois de uns 5 minutos → os novos logs mostram apenas o tráfego rejeitado
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Esta demo é um ótimo projeto de Blue Team para o seu lab: ativar os flow logs só com o tráfego rejeitado na VCN das suas VMs. Você vai ver, na prática, as tentativas de acesso que a internet faz o tempo todo contra IPs públicos, como as varreduras na porta 22 (SSH) e em outras portas comuns. Isso também mostra na prática por que vale fechar o SSH público agora que você usa o Tailscale.

Antes de ativar, confira o custo: os flow logs geram dados no serviço de Logging. Com amostragem baixa e filtro só de rejeitados, o volume fica pequeno, mas o seu orçamento é de US$ 1, então vale checar o Free Tier de logs.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O capture filter tem um tipo: flow logs ou VTAP.
- Taxa de amostragem: o percentual do tráfego que é registrado.
- Traffic disposition: accept, reject ou ambos.
- Os flow logs precisam de um log group.
- Enablement point: VCN, subnet ou recursos individuais.
- A mudança no filtro leva alguns minutos para valer.
- Os logs ficam em JSON, e dá para abrir cada registro para investigar.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os dois tipos de capture filter?
2. O que é a taxa de amostragem (sampling rate)?
3. O que é preciso criar antes de ativar os flow logs?
4. Em quais níveis os flow logs podem ser ativados (enablement points)?
5. Por que filtrar só o tráfego rejeitado pode ser útil para segurança?
## Referências
- Documentação oficial da OCI: link da página relacionada
