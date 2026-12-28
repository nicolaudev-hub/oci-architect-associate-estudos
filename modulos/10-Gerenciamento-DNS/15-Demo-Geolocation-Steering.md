# Módulo 10 · Aula 15 — Demo: Geolocation Steering

> 📅 Data: 2026-12-28 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
A demo usa uma steering policy de geolocalização para que o mesmo nome, be.ocicertified.net, entregue sites diferentes conforme o país do usuário: quem acessa dos EUA recebe o site em inglês (o Load Balancer de Phoenix), e quem acessa da Alemanha recebe o site em alemão. Um detalhe curioso mostra bem o conceito: a VM do site alemão fica fisicamente em Phoenix. O que conta é onde o usuário está, e não onde o servidor está.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O cenário**

    be.ocicertified.net
      ├── usuário nos EUA      → pool "USA": o Load Balancer de Phoenix (site em inglês)
      └── usuário na Alemanha  → pool "Germany": a GermanVM (site em alemão, hospedado em Phoenix!)

- Para testar como se estivesse na Alemanha: uma VM Windows na região de Frankfurt, acessada por RDP (Remote Desktop)

**1. Criar a policy:** Traffic Management Steering Policies → tipo: Geolocation Steering → nome: GeoSteer

**2. Os answer pools**

| Pool | Resposta | Tipo | RDATA |
|---|---|---|---|
| Germany | Frankfurt | A | O IP da GermanVM |
| USA | Phoenix | A | O IP do Load Balancer (as VMs do LB não têm IP público) |

**3. As regras de geolocalização**

| Regra | Localização | Prioridade dos pools |
|---|---|---|
| 1 | Alemanha | 1º Germany, 2º USA |
| 2 | Estados Unidos | 1º USA, 2º Germany |

- Cada regra exige um segundo pool, de backup: se o primeiro falhar, o usuário recebe o outro
- Dá para escolher países, regiões e até estados. Digitar o nome é mais rápido do que rolar a lista

**4. Health check:** reaproveitado um HTTP de uma demo anterior

**5. Attachment:** o subdomínio be na zona ocicertified.net

**6. Testar**
- Nos EUA → http://be.ocicertified.net → virtual_machine_1 (inglês) ✅
- Na VM de Frankfurt → be.ocicertified.net → virtuelle_maschine (alemão) ✅
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Um detalhe técnico que ajuda a entender o teste: para o DNS, a "localização do usuário" geralmente vem do endereço IP de quem faz a consulta (o servidor recursivo que o usuário usa). Por isso a demo precisou de uma VM em Frankfurt, com IP alemão: não adiantava só mudar o idioma do navegador.

Fechando o módulo 10, repare como as três demos se complementam:
- Failover → disponibilidade (se uma região cair)
- Load balancer → distribuição (dividir o tráfego entre regiões)
- Geolocation → experiência (conteúdo certo para cada país, e menor latência quando o servidor fica perto do usuário)

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Geolocation steering = decide pela localização do usuário, não pela do servidor.
- O mesmo nome pode devolver respostas diferentes conforme o país.
- Cada regra precisa de uma prioridade de pools, com um pool de backup.
- A localização pode ser por país, região ou até estado.
- A resposta de um pool pode ser o IP de um Load Balancer ou de uma VM.
- O health check continua valendo: se o pool principal falhar, entra o de backup.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que decide a resposta numa policy de geolocalização: a localização do usuário ou a do servidor?
2. Por que a demo funcionou mesmo com o site alemão hospedado em Phoenix?
3. Por que cada regra precisa de um segundo pool?
4. Como a demo simulou um usuário na Alemanha?
5. Compare as policies de failover, load balancer e geolocation: qual problema cada uma resolve?
## Referências
- Documentação oficial da OCI: link da página relacionada
