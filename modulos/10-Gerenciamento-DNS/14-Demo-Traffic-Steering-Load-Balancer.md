# Módulo 10 · Aula 14 — Demo: Traffic Steering Load Balancer

> 📅 Data: 2026-12-28 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo cria uma steering policy de load balancer no DNS: o nome iam.ocicertified.net manda 60% das resoluções para Phoenix e 40% para Osaka. A lição principal é que esse balanceamento é global (entre regiões), mas acontece por resolução de DNS, e não por requisição. Por causa do cache do resolver local e do navegador, o usuário fica "preso" no mesmo destino até o TTL expirar.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **DNS load balancer × Load Balancer da VCN**

| | Steering policy de load balancer (DNS) | Load Balancer da VCN (módulo 9) |
|---|---|---|
| Escopo | Global: vários domínios e várias regiões | Regional, preso a uma VCN |
| Decide | A cada resolução de DNS | A cada requisição |

**O cenário**
- Phoenix: o Load Balancer (com a VM3 parada de propósito, então ele responde só com a VM1)
- Osaka: a VM2 sozinha

**1. Criar a policy:** Traffic Management Steering Policies → tipo: Load Balancer → nome: Phoenix 60 → TTL: 60 segundos

**2. As respostas**

| Nome | Tipo | RDATA | Peso | Eligible |
|---|---|---|---|---|
| Phoenix | A | O IP do Load Balancer | 60 | ✅ |
| Osaka | A | O IP da VM2 | 40 | ✅ |

- Eligible = o endpoint pode ser usado nas respostas. Desmarcar tira o endpoint de circulação, o que é útil para manutenção.

**3. Health check:** novo → intervalo de 10 segundos

**4. Attachment:** o subdomínio iam na zona ocicertified.net

**5. Testar**
- Janela anônima (para escapar do cache do navegador) → http://iam.ocicertified.net → VM1
- Atualizar várias vezes → continua na VM1
- Só depois de esperar o TTL e os caches expirarem → VM2, e ela também "gruda" por um tempo
- No conjunto, ao longo do tempo: cerca de 60% Phoenix e 40% Osaka
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Esta demo confirma na prática o que vimos na aula 10.11: o balanceamento por DNS é "grosso". Ele não divide requisição por requisição, divide usuário por usuário (ou resolver por resolver), ao longo do tempo. Para uma migração gradual (90/10) isso funciona muito bem, mas não substitui um Load Balancer quando você precisa distribuir cada requisição.

Dica de troubleshooting útil para o seu lab: quando mudar um registro DNS e não ver a mudança, não é bug, é cache. Para conferir a resposta "de verdade", pergunte direto a um servidor de DNS, sem passar pelo cache do seu sistema:

    dig @8.8.8.8 seudominio.com
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O load balancing por DNS é global (várias regiões). O Load Balancer da VCN é regional.
- Os pesos definem a proporção de respostas (60/40).
- Eligible desmarcado = o endpoint sai das respostas, sem precisar apagá-lo (útil para manutenção).
- A distribuição depende do cache: o resolver local e o navegador guardam a resposta até o TTL expirar.
- Testar com janela anônima evita o cache do navegador, mas não o do resolver DNS.
- O health check continua valendo: um endpoint fora do ar sai das respostas.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre a steering policy de load balancer e o Load Balancer da VCN?
2. Por que, ao atualizar a página várias vezes, o usuário continuava caindo no mesmo destino?
3. O que significa deixar um endpoint como "eligible"? Quando você desmarcaria essa opção?
4. Por que a demo usou uma janela anônima? Isso elimina todo o cache?
5. Para que tipo de cenário o balanceamento por DNS funciona bem?
## Referências
- Documentação oficial da OCI: link da página relacionada
