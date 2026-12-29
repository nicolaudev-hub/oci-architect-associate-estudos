# Módulo 14 · Aula 03 — Demo: criar uma Burstable Instance

> 📅 Data: 2026-12-29 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A demo cria uma burstable instance (E5 com 4 OCPUs e baseline de 12,5%) e põe a CPU no limite com o stress-ng, em dois momentos. Logo após a criação, a instância fica presa no baseline. Depois de um dia ociosa, ela consegue fazer o burst e usar 100% da CPU. A lição mais importante: o gráfico de uso de CPU do console mostra 100% nos dois casos, e só dentro da VM dá para ver a diferença.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| 
**1. Criar a instância**
- Conferir a região (canto superior direito) → nome: demo-burstable → capacidade on demand → Oracle Linux
- Change shape → VM → AMD → E5 → 4 OCPUs e 16 GB de memória
- Ativar o toggle burstable (só aparece em shapes compatíveis) → baseline de 12,5% (1/8 da capacidade) ou 50% (metade)
- VCN demovcn, subnet pública, chave pública colada pelo Cloud Shell → Create

**2. Instalar as ferramentas na VM**

    sudo dnf repolist
    sudo dnf config-manager --enable <repositório-EPEL>
    sudo dnf install stress-ng nmon

- stress-ng: gera carga de CPU de propósito
- nmon: mostra o uso de cada CPU no terminal
- O EPEL é um repositório extra de pacotes para Oracle Linux e RHEL (a transcrição diz "Apple repository", mas é EPEL)

**3. Teste 1: logo após a criação (sem burst)**

    stress-ng --cpu 8 &
    nmon      # depois a tecla c, para ver as CPUs

- 4 OCPUs = 8 vCPUs, daí o --cpu 8. O & manda o processo para segundo plano
- No nmon, a coluna user mostra ~12-13% e a coluna steal ~87%: a instância está presa no baseline
- Mas o gráfico de CPU do console mostra 100%

**4. Teste 2: depois de um dia ociosa (com burst)**
- A instância ficou um dia abaixo do baseline, acumulando "crédito" para o burst
- O mesmo stress-ng → no nmon, a coluna user fica em 98-100%: a instância está usando toda a CPU

**Como ler o nmon**

| Coluna | Significado | Sem burst | Com burst |
|---|---|---|---|
| user | CPU usada pelos seus processos | ~12,5% | ~100% |
| steal | CPU que a VM quis usar, mas o host não entregou | ~87% | baixa |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O "steal time" é um conceito que vale ouro em troubleshooting de VMs em qualquer nuvem: se a aplicação está lenta, o monitoramento mostra 100% de CPU, mas o steal está alto, o problema não é o seu código, é o host que não está entregando CPU. Dá para ver o steal com top (coluna st), htop ou nmon.

E dá para testar no seu lab sem custo: rode o top na A1 ou na E2 e olhe a coluna st. Nas VMs Always Free E2.1.Micro, que também limitam a CPU, você pode ver o steal subir sob carga. Isso também pode virar um painel no Grafana (o node_exporter coleta o steal com o modo "steal" da métrica node_cpu_seconds_total).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O toggle burstable só aparece em shapes compatíveis.
- Baseline: 12,5% (1/8) ou 50% (1/2).
- O burst depende de a instância ter ficado abaixo do baseline (na média das últimas 24 h) e de o host ter capacidade sobrando.
- O gráfico de uso de CPU do console não mostra se a instância está limitada: ele marca 100% mesmo presa no baseline. O limite só aparece dentro da VM (coluna steal).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde se ativa a opção burstable, e em que tipo de shape ela aparece?
2. Por que a demo usou stress-ng --cpu 8 numa instância de 4 OCPUs?
3. No primeiro teste, o que as colunas user e steal mostravam? O que isso significa?
4. Por que o gráfico de CPU do console não basta para saber se a instância está presa no baseline?
5. O que precisou acontecer para a instância conseguir fazer o burst no segundo teste?
## Referências
- Documentação oficial da OCI: link da página relacionada
