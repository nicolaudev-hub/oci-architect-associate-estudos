# Módulo 09 · Aula 09 — Private Load Balancer

> 📅 Data: 2026-12-24 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
O Load Balancer privado fica numa subnet privada, recebe um IP privado e só é acessível de dentro da VCN, isolado da internet. É usado para melhorar a segurança quando o balanceamento é interno, por exemplo entre a camada web e a camada de aplicação. Ele também tem um par primário + standby, só que com um IP privado flutuante, o que faz ele consumir 3 IPs da subnet.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Quando usar:** quando o LB precisa ficar isolado da internet, para melhorar a postura de segurança.

**Características**
- Fica numa subnet privada e recebe um IP privado, que é o ponto de entrada do tráfego
- Acessível só de dentro da VCN onde está a subnet
- Uma única subnet abriga o primário e o standby

**IPs consumidos: 3 IPs privados da subnet**
1. O do LB primário
2. O do LB standby
3. O IP privado flutuante (o ponto de entrada, que muda de LB no failover)

**Público × privado**

| | LB público | LB privado |
|---|---|---|
| Subnet | Pública | Privada |
| Ponto de entrada | IP público flutuante | IP privado flutuante |
| Acesso | Pela internet | Só de dentro da VCN |
| Subnets exigidas (região multi-AD) | 1 regional ou 2 específicas de AD | 1 só |
| IPs privados consumidos | 2 (primário + standby) | 3 (primário + standby + flutuante) |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Uma arquitetura de três camadas bem comum usa os dois tipos juntos:

    Internet ──► LB público ──► camada web ──► LB privado ──► camada de aplicação ──► banco de dados

O LB público recebe os usuários, e o LB privado distribui o tráfego interno entre os servidores de aplicação, que nunca ficam expostos. Se perguntarem numa entrevista "por que um LB privado?", a resposta é: para balancear o tráfego entre camadas internas sem expor nada à internet.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- LB privado = subnet privada + IP privado + acesso só de dentro da VCN.
- Precisa de uma única subnet para o primário e o standby.
- Consome 3 IPs privados: primário, standby e o IP flutuante.
- LB público consome 2 IPs privados + 1 IP público. LB privado consome 3 IPs privados. Essa comparação é pegadinha clássica.
- Motivo principal para usar: segurança, isolando o LB da internet.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quando faz sentido usar um Load Balancer privado?
2. De onde o LB privado pode ser acessado?
3. Quantas subnets o LB privado exige para o primário e o standby?
4. Quantos IPs privados ele consome, e para que serve cada um?
5. Compare o consumo de IPs de um LB público e de um LB privado.
## Referências
- Documentação oficial da OCI: link da página relacionada
