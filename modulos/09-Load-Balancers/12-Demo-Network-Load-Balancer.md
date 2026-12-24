# Módulo 09 · Aula 12 — Demo: Network Load Balancer

> 📅 Data: 2026-12-24 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo usa um Network Load Balancer para algo que um LB de camada 7 não faz: balancear SSH (TCP na porta 22) entre duas VMs. Ela também mostra o uso de um IP público reservado no NLB e deixa clara uma diferença de comportamento: com o hash de 5-tuple, a distribuição não é alternada como no round robin.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O cenário**

    Cloud Shell ──SSH (TCP 22)──► NLB público (IP reservado) ──┬──► VM1
                                                              └──► VM3

**1. Criar o NLB:** Networking → Load Balancers → Network Load Balancer → Create

**2. Configurações**
- Nome: demo network load balancer → visibilidade: pública → só aparece a subnet pública
- IP: IPv4 reservado (criado antes). Se o NLB for apagado e recriado, o mesmo IP pode ser reaproveitado

**3. Listener**
- Nome: Demo_NLB_Listener → protocolo: TCP → porta: 22
- Timeout: 1.800 segundos (30 minutos)

**4. Backend set**
- Nome: demo_bes → Add Backends
- Os backends podem ser escolhidos pela instância (selecionando qual IP dela usar, já que uma VM pode ter vários) ou informando o IP diretamente
- VM1 e VM3

**5. Health check:** TCP na porta 22

**6. Política:** 5-tuple hash (a padrão). As security lists foram configuradas manualmente

**7. Testar**
- Esperar a saúde geral ficar "OK"
- ssh -i <chave> opc@<IP reservado do NLB> várias vezes
- Resultado: VM3, VM3, depois VM1. Na troca de servidor, o SSH pede para aceitar a fingerprint de novo, porque é outra máquina respondendo no mesmo IP
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
A troca de fingerprint é um detalhe que mostra por que, no mundo real, quase ninguém faz SSH administrativo através de um balanceador: cada backend tem a sua própria chave de host, e o cliente SSH estranha quando a "mesma" máquina muda de chave. O normal é acessar cada servidor individualmente, por um bastion ou por uma VPN, que é exatamente o que você faz com o Tailscale. O SSH na demo serve só para mostrar que o NLB balanceia TCP genérico.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O NLB balanceia qualquer TCP (aqui, SSH), não só HTTP.
- Listener TCP com porta definida e timeout de inatividade configurável.
- Backends: por instância (escolhendo o IP dela) ou por endereço IP.
- Health check TCP para um serviço TCP (porta 22).
- 5-tuple hash não é round robin: o resultado depende dos IPs, das portas e do protocolo de cada conexão, então a mesma VM pode aparecer várias vezes seguidas.
- IP reservado no NLB = o IP sobrevive ao recriar o balanceador (aula 6.4).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que a demo usou um NLB, e não um Load Balancer, para balancear SSH?
2. Quais são as duas formas de adicionar um backend ao NLB?
3. Por que a sequência foi VM3, VM3, VM1, e não uma alternância?
4. Qual é a vantagem de usar um IP reservado no NLB?
5. Por que o SSH pediu de novo para aceitar a fingerprint ao cair na outra VM?
## Referências
- Documentação oficial da OCI: link da página relacionada
