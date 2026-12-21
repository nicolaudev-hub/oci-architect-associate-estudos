# Módulo 05 · Aula 13 — Demo Internet Gateway

> 📅 Data: 2026-12-20 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo prova na prática a aula anterior: uma VM com IP público numa subnet pública continua inacessível até existir um Internet Gateway com rota apontando para ele.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  Passo a passo da demo

1. O "antes"

A instância public01 está na subnet pública, com IP público.
ssh -i ~/.ssh/mykey.priv opc@<IP público> → ⏳ timeout, porque ainda não existe IGW.

2. Criar o IGW

VCN → Gateways → Create Internet Gateway → nome demoIGW
O instrutor não numerou o nome de propósito: como só existe 1 IGW por VCN, não há necessidade de "01".

3. Criar a rota

Conferir que a subnet pública usa a route table padrão
Add Route Rules → Target type: Internet Gateway → Destination: 0.0.0.0/0 → Target: demoIGW

4. O "depois"

O mesmo comando ssh → pede para aceitar a fingerprint do servidor (primeira conexão) → ✅ conectado
Teste dentro da VM:
bash
curl icanhazip.com

Ele retorna o IP público da instância, mostrando que a VM sai para a internet com esse IP.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Rode nas suas VMs:

bash
curl icanhazip.com

Compare o resultado com o IP público que aparece no console. Na A1, isso vai ser útil quando configurar o DNS do domínio do GPS: o registro precisa apontar exatamente para esse IP.

Dica de troubleshooting que vale guardar:

Timeout → problema de rede: rota, IGW, security list ou firewall bloqueando em silêncio.
Connection refused → a rede chegou até a VM, mas nenhum serviço está escutando naquela porta.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
IP público sozinho não basta. Sem IGW e sem rota, a conexão dá timeout, e não "conexão recusada". O timeout é o sintoma clássico de problema de rede ou rota.
IGW criado, mas sem rota = nada funciona. A sequência é sempre gateway → regra na route table.
A demo também dependia da security list padrão, que já libera o SSH (porta 22) de qualquer lugar (aula 5.7). Por isso não foi preciso abrir porta nenhuma.
Políticas de IAM: o slide inicial mostra que a demo assume os recursos de rede num compartment e as instâncias em outro, com policies separadas. É o mesmo raciocínio de compartments e menor privilégio dos módulos 2 e 3.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Por que o SSH deu timeout antes de criar o IGW, se a VM tinha IP público?
Por que o instrutor não colocou número no nome do IGW?
Qual é a diferença entre um erro de timeout e um connection refused?
Por que não foi preciso abrir a porta 22 na demo?
## Referências
- Documentação oficial da OCI: link da página relacionada