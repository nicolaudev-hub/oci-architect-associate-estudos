# Módulo 13 · Aula 07 — Bare Metal × Virtual Machine × Dedicated Hosts

> 📅 Data: 2026-12-29 · ⏱️ Duração: 2 min

## Resumo em 3 linhas
A OCI oferece três formas de usar o hardware: bare metal (o servidor físico inteiro, só seu), máquinas virtuais (VMs que dividem um servidor físico com outros clientes) e dedicated host, que mistura os dois: são VMs, mas rodando num servidor físico reservado só para você. A escolha depende de desempenho, licenças e exigências de isolamento.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os três modelos**

    BARE METAL            VM                         DEDICATED HOST
    [ servidor físico ]   [ servidor físico ]        [ servidor físico ]
    [  só seu, direto ]   [ hipervisor ]             [ hipervisor ]
                          [VM sua][VM de outros]     [VM sua][VM sua][VM sua]

| Modelo | O que é | Quando usar |
|---|---|---|
| Bare metal | Acesso direto ao hardware de um servidor físico dedicado: o máximo de desempenho e um isolamento forte | Cargas que não são virtualizadas, cargas que exigem muito desempenho, licenças próprias (BYOL) e cargas que precisam de um hipervisor específico |
| VM | Roda em cima do servidor físico, que um hipervisor divide em máquinas menores | Aplicações que não precisam do desempenho e dos recursos de uma máquina física inteira |
| Dedicated host | Várias VMs rodando num servidor físico que é inteiro de um único cliente | Exigências de compliance e regulatórias de isolamento, que impedem o uso de infraestrutura compartilhada |

**Hipervisor:** o software que roda sobre o servidor físico e divide o hardware em várias VMs.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
As suas três instâncias são VMs comuns: dividem o servidor físico com VMs de outros clientes da OCI, separadas pelo hipervisor. Para o seu lab, isso é o ideal: é o modelo mais barato (e o único possível no Always Free).

Uma forma de lembrar os três modelos é pensar em moradia:
- Bare metal = uma casa inteira só sua
- VM = um apartamento num prédio com vizinhos
- Dedicated host = um prédio inteiro só seu, dividido em vários apartamentos que você usa
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Bare metal = acesso direto ao hardware, máximo desempenho e isolamento.
- Casos de uso do bare metal: cargas não virtualizadas, alto desempenho, BYOL e hipervisor próprio.
- VM = sobre o hardware, via hipervisor, para quem não precisa de um servidor inteiro.
- Dedicated host = VMs, mas num servidor físico só seu.
- "Compliance exige que eu não compartilhe hardware com outros clientes, mas quero usar VMs" → dedicated host.
- "Preciso instalar o meu próprio hipervisor" → bare metal.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre bare metal e VM?
2. Cite três casos de uso para instâncias bare metal.
3. O que é um dedicated host? Em que ele se parece com o bare metal, e em que se parece com a VM?
4. Uma empresa precisa de VMs, mas uma regra de compliance proíbe compartilhar o servidor físico com outros clientes. O que ela deve usar?
5. O que é um hipervisor?
## Referências
- Documentação oficial da OCI: link da página relacionada
