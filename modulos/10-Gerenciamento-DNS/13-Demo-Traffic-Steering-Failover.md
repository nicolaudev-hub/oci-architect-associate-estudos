# Módulo 10 · Aula 13 — Demo: Traffic Steering Failover

> 📅 Data: 2026-12-28 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo monta um failover entre regiões usando só DNS: o nome get.ocicertified.net leva normalmente ao Load Balancer em Phoenix (VM1 e VM3), e, se ele ficar fora do ar, a resposta passa a ser o IP de uma VM reserva em Osaka (VM2). Um health check HTTP detecta a falha, e um TTL de 60 segundos faz os usuários mudarem de destino rápido.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar a steering policy**
- Networking → DNS Management → Traffic Management Steering Policies → tipo: Failover
- TTL: 60 segundos

**2. As respostas (answers)**

| Nome | Tipo | RDATA |
|---|---|---|
| US | A | O IP do Load Balancer em Phoenix |
| Japan | A | O IP da VM2 em Osaka |

- Prioridade: US primeiro, Japan depois

**3. Health check**
- Criar um novo → tipo HTTP (são servidores web, então ele verifica se as páginas respondem)

**4. Attachment**
- Subdomínio: get (um domínio de terceiro nível) → zona: ocicertified.net

**5. Testar o caminho normal**
- http://get.ocicertified.net → VM1, VM3, VM1, VM3 (o LB de Phoenix) ✅

**6. Provocar o failover**
- Parar (stop) a VM1 e a VM3 em Phoenix → o LB fica sem backends saudáveis
- Atualizar a página → VM2, em Osaka ✅

**7. A volta**
- Ligar de novo a VM1 e a VM3
- Depois que o health check confirma que Phoenix voltou e o TTL expira → o tráfego volta para o LB de Phoenix, e Osaka volta a ser reserva
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que a demo mostra dois níveis de alta disponibilidade trabalhando juntos:
- Dentro da região, o Load Balancer cuida de um servidor que cai (VM1 ou VM3).
- Entre regiões, o failover do DNS cuida de uma região inteira que fica fora do ar.

É o desenho clássico de recuperação de desastre (DR). E ele confirma o ponto da aula 10.11: a troca para Osaka não foi instantânea. Foi preciso o health check perceber a falha e o TTL expirar. Com um TTL de 1 hora, os usuários ficariam até 1 hora tentando o endereço que caiu.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Failover por DNS = primário + secundário, com health check obrigatório para detectar a falha.
- Os endpoints podem estar em regiões diferentes (aqui, EUA e Japão).
- Uma resposta pode ser o IP de um Load Balancer ou de uma VM: para o DNS, ambos são só um registro A.
- O TTL baixo (60 s) faz a mudança chegar rápido aos usuários.
- A volta ao primário é automática: depende do health check e da expiração do TTL.
- A policy pode ser ligada a um subdomínio específico (get), sem afetar o resto da zona.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que componente detecta que o primário caiu?
2. Por que a demo usou um TTL de 60 segundos?
3. O endpoint secundário precisa ser um Load Balancer?
4. Como a demo provocou o failover?
5. Depois que Phoenix voltou, o que precisou acontecer para o tráfego voltar para lá?
## Referências
- Documentação oficial da OCI: link da página relacionada
