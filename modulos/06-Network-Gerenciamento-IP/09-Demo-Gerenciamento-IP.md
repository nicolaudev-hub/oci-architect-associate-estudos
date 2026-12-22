# Módulo 06 · Aula 9 — Demo Gerenciamneto IP

> 📅 Data: 2026-12-22 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
A demo percorre a suíte IP Management e junta tudo do módulo na prática: reservar um IP público, associá-lo a um IP privado secundário, iniciar um BYOIP e criar um IP pool. Ela também mostra o que acontece quando o pool está vazio.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Passo a passo da demo

1. Reservar um IP público

Networking → IP Management → Reserved Public IPs → Reserve → nome MyIPdemo → origem Oracle
Caso de uso citado: um Load Balancer. Com IP efêmero, se o LB for apagado, o IP se perde e não há garantia de recuperá-lo. Com o reservado, você recria o LB com o mesmo IP.

2. Ver os IPs de uma instância

Instância → Networking → Attached VNICs → VNIC → IP Administration
O IP privado primário e o IP público aparecem como efêmeros
🆕 O IP privado também tem "lifetime" e pode ser efêmero ou reservado. Reservado, ele não é liberado para outro recurso da subnet se a instância for apagada.

3. Adicionar um IP privado secundário

Na VNIC → Assign secondary private IP
CIDR prefix (opcional): se ficar vazio, o IP sai da faixa da subnet (/24). Também dá para forçar uma faixa menor, entre /18 e /32, mas ela precisa caber dentro da subnet: numa subnet /24, um /18 falha.
IP público: escolher o reservado MyIPdemo → ✅ público reservado + privado efêmero

Isso confirma a regra da aula 6.2: IP reservado pode ir para um IP privado secundário, e o efêmero não.

4. Iniciar um BYOIP

Bring Your Own IP → Import → nome MyIPs → o prefixo
Pegar o token → levar ao RIR → só depois clicar em Finish import
Na tela de detalhes aparecem o ASN de origem (indica o dono do bloco; na demo, a própria Oracle), os blocos /24 que o compõem (256 IPs cada), o status de anúncio (ainda não anunciado) e a data de validação do token

5. Criar um IP pool

Public IP Pools → Create → o pool nasce vazio
Os blocos BYOIP só podem ser adicionados depois de validados (até lá, a opção fica cinza)

6. Reservar um IP a partir do pool vazio

Agora a origem mostra duas opções: Oracle e o seu pool
Escolhendo o pool vazio → ❌ falha, porque não há IPs
Escolhendo Oracle → ✅ funciona  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab

Os passos 1 e 2 desta demo são exatamente o roteiro de troca de IP da A1 que montamos na aula 6.4. Agora você já viu as telas de verdade. Quando chegar a hora do domínio do GPS, vai ser rápido.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Load Balancer + IP reservado é um caso de uso clássico, porque preserva o IP mesmo se o LB for recriado.
O IP privado também pode ser reservado, não só o público.
IP privado secundário: prefixo opcional de /18 a /32, sempre dentro da faixa da subnet.
Reservado → pode ir para o IP privado secundário.
BYOIP: Finish import só depois do token no RIR. O ASN de origem mostra quem é o dono do bloco.
Pool vazio = reserva falha. Ele só funciona depois do BYOIP validado.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Por que usar um IP reservado num Load Balancer?
O IP privado de uma instância pode ser reservado? O que isso evita?
Numa subnet /24, você pode pedir um IP privado secundário com prefixo /18? Por quê?
O que acontece ao reservar um IP a partir de um pool que ainda está vazio?
O que o "ASN de origem" mostra na tela do BYOIP?
## Referências
- Documentação oficial da OCI: link da página relacionada