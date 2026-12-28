# Módulo 11 · Aula 06 — Demo: Network Path Analyzer

> 📅 Data: 2026-12-28 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo usa o Network Path Analyzer para descobrir por que uma VM numa subnet privada não alcança o DNS da Cloudflare (1.1.1.1), mesmo com um NAT Gateway criado. A análise aponta o problema na hora: falta a rota. Depois de adicionar a regra 0.0.0.0/0 → NAT Gateway, a nova análise mostra o caminho liberado, salto por salto, inclusive a tradução de endereço feita pelo NAT.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O problema:** a VM privada (em Sydney) não chega ao 1.1.1.1, apesar de existir um NAT Gateway.

**1. Criar a análise:** Networking → Network Command Center → Network Path Analyzer → Create path analysis

| Campo | Valor na demo |
|---|---|
| Nome | flare |
| Protocolo | TCP |
| Origem | Um recurso da OCI (VM privada) ou um IP. Também aceita Load Balancer, NLB, VLAN ou uma subnet inteira (CIDR) |
| Porta de origem | Curinga (qualquer porta efêmera) |
| Destino | 1.1.1.1, porta 53 |
| Direção | Unidirecional (o servidor DNS não inicia conexões com a VM) |

- A análise também pode ser salva como stack (do Resource Manager)

**2. Resultado da 1ª análise: Unreachable ❌**
- Clicando no segmento do caminho: sem rota (no route)
- Já a segurança estava permitindo: a regra de egress liberava tudo
- Na route table da subnet: havia rotas para o LPG e o DRG, mas nenhuma para a internet

**3. A correção**
- Route table da subnet → Add route rule → Target: NAT Gateway → Destino: 0.0.0.0/0 → MyNAT

**4. Resultado da 2ª análise: Reachable ✅**
- O caminho completo: IP privado da VM → MyNAT → tradução para o IP público do NAT → 1.1.1.1
- Os detalhes de cada etapa: roteamento encaminhado (forwarded), egress liberado pela segurança, e o retorno liberado porque a regra é stateful
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que é exatamente o mesmo problema da demo do NAT Gateway (aula 5.15), quando o ping para 1.1.1.1 dava timeout por falta de rota. Lá, o diagnóstico foi feito na mão. Aqui, o NPA aponta direto "no route", e economiza o tempo de olhar tabela por tabela.

Um detalhe técnico: a demo testou TCP na porta 53. Na prática, as consultas DNS comuns usam UDP na porta 53 (o TCP é usado em respostas grandes). Num teste real, vale analisar os dois protocolos.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A origem pode ser um IP ou um recurso da OCI: VM, LB, NLB, VLAN ou subnet.
- Para tráfego que só sai (como uma consulta a um DNS externo), basta a análise unidirecional.
- O NPA separa o diagnóstico em roteamento e segurança, e aponta qual dos dois falhou.
- Não envia pacotes: simula o tráfego com base nas route tables, security lists e NSGs.
- A análise pode ser salva como stack.
- Ter o gateway não basta: sem a regra na route table, o tráfego não chega até ele (a mesma lição das aulas 5.11 e 5.15).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que tipos de origem o NPA aceita numa análise?
2. Por que a demo escolheu a análise unidirecional?
3. Qual foi o problema encontrado na primeira análise? A segurança estava bloqueando?
4. Como o problema foi corrigido?
5. O que a segunda análise mostrou sobre o papel do NAT Gateway no caminho?
## Referências
- Documentação oficial da OCI: link da página relacionada
