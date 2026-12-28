# Módulo 09 · Aula 08 — Demo: Public Load Balancer

> 📅 Data: 2026-12-24 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A demo monta uma arquitetura de duas camadas: dois servidores web (NGINX) numa subnet privada, sem IP público, e um Load Balancer público na frente deles. O cliente só fala com o LB, que distribui as requisições em round robin entre os dois servidores. A peça que faz tudo funcionar são as duas security lists, uma em cada subnet.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O cenário**

    Internet ──► LB público (subnet pública) ──┬──► VM1 (subnet privada, AD1)
                                               └──► VM3 (subnet privada, AD3)

- As VMs ficam em ADs e fault domains diferentes, e não têm IP público
- Você não escolhe em qual AD o LB fica: é um serviço gerenciado

**1. Criar o LB:** Networking → Load Balancers → Create Load Balancer

**2. Configurações principais**
- Nome: Demo_LB → tipo: público
- IP público: efêmero (dava para usar um reservado, se houvesse)
- VCN e subnet: só aparecem as subnets públicas, porque o LB é público
- Shape: flexível, mínimo 10 e máximo 10 Mbps (o padrão). O shape dinâmico só aparece em tenancies antigas
- Opcional: política de WAF (firewall de aplicação web) e de Web Application Acceleration (não usadas)
- O compartment do LB pode ser diferente do compartment dos backends

**3. Backend set**
- Política: weighted round robin
- Backends: VM1 e VM3
- Health check: HTTP na porta 80 (o NGINX está rodando)
- Nome: demo_backend_set
- A opção de adicionar as regras de segurança automaticamente ficou desmarcada, porque as security lists já tinham sido criadas à mão
- Persistência de sessão: desabilitada

**4. Listener**
- Nome: Demo_Listener → protocolo: HTTP (não HTTPS, porque não havia certificado)
- Logs de erro: desligados

**5. Resultado**
- O status vai de "Creating" para "Active", e a saúde geral (overall health) vai de "Pending" para "OK"
- Abrindo o IP do LB no navegador: VM1, VM3, VM1, VM3... ✅ (round robin)

**6. As security lists (o que faz tudo funcionar)**

| Security list | Subnet | Regra de entrada |
|---|---|---|
| Default | Pública (onde está o LB) | 0.0.0.0/0 → TCP 80 (a internet inteira chega ao LB) |
| Privada | Privada (onde estão as VMs) | Só a partir do CIDR da subnet pública → TCP 80 (só o LB chega às VMs) |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Esta demo é praticamente a arquitetura ideal do GPS que discutimos no módulo 5: o ponto de entrada público na frente, e os serviços sem IP público atrás. A regra de segurança da subnet privada ("só aceito tráfego vindo da subnet pública") é menor privilégio aplicado à rede. Ainda mais restrito seria usar NSGs, liberando o tráfego só do NSG do LB.

E dá para praticar: o Always Free da OCI costuma incluir um Load Balancer flexível de 10 Mbps, exatamente o shape usado na demo. Confira na sua conta antes de criar.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Arquitetura clássica: LB na subnet pública e backends na subnet privada, sem IP público.
- Você não escolhe o AD do LB.
- Na criação, só aparecem as subnets compatíveis com o tipo (público → só as subnets públicas).
- O LB e os backends podem ficar em compartments diferentes.
- O health check precisa combinar com a aplicação (HTTP 80 para o NGINX).
- Overall health "OK" = o LB está conseguindo conversar com os backends.
- São necessárias duas regras: a internet → LB (subnet pública) e o LB → backends (subnet privada, aceitando só a subnet pública).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que os servidores web ficaram numa subnet privada?
2. Na criação do LB, por que só apareceu a subnet pública?
3. O que significa a saúde geral do LB estar "OK"?
4. Quais regras de segurança foram necessárias, e em quais subnets?
5. Como você deixaria a regra da subnet privada ainda mais restrita?
## Referências
- Documentação oficial da OCI: link da página relacionada
