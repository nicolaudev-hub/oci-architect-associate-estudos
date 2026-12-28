# Módulo 11 · Aula 03 — Inter-Region Latency

> 📅 Data: 2026-12-28 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
O Inter-Region Latency Dashboard mostra a latência de ida e volta (round-trip time) entre todos os pares de regiões de um realm da OCI, medida no backbone privado da Oracle. Ele tem uma visão atual e outra histórica (30 dias), e serve principalmente para escolher regiões (para DR, por exemplo) e para investigar problemas de desempenho.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Backbone da OCI:** a rede IP privada e global que a Oracle usa para a comunicação entre as regiões. A latência do dashboard reflete o tráfego que passa por esse backbone.

**O que o dashboard mostra:** a média da latência de ida e volta, em milissegundos, para todos os pares de regiões do realm.

**Limitações**
- Não está disponível em realms que têm uma única região
- Os números não são da sua tenancy: são estatísticas gerais entre as regiões, para planejamento (transferência de dados, backups)

**Os dois gráficos**

| Gráfico | O que mostra | Atualização |
|---|---|---|
| Current inter-region round-trip time | Uma "foto" atual: a média dos últimos 5 minutos, para cada par origem-destino | A cada minuto |
| Inter-region round-trip time (histórico) | A visão dos últimos 30 dias para um par de regiões que você escolhe | Histórico |

Exemplo da aula: Frankfurt → Ashburn ≈ 97,24 ms (média dos últimos 5 minutos).

**Casos de uso**

| Caso de uso | Como ajuda |
|---|---|
| Planejamento de rede | Mostra o impacto de desempenho de cada escolha de região, junto com outros fatores (DR, compliance, residência de dados) |
| Troubleshooting de desempenho | Permite validar o desempenho da rede, atual e histórico |
| Monitoramento integrado | Os dados estão disponíveis pela Monitoring API, e podem ir para a sua plataforma de monitoramento, com alertas quando a latência passar de um limite |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Dois usos práticos para você:
- Planejar DR: se um dia quiser uma cópia do GPS em outra região, o dashboard mostra a latência entre a sua home region e as candidatas, e ajuda a escolher a mais próxima para a sincronização de dados.
- Monitorar: como os dados saem pela Monitoring API, dá para levá-los ao seu Grafana (existe um plugin de data source da OCI para ele) e criar um alerta no Discord se a latência passar de um limite, do mesmo jeito que você fez com o alerta "VM fora do ar".

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Mede a latência de ida e volta (round-trip) entre regiões, no backbone da OCI.
- Não está disponível em realms com uma única região.
- Os dados não são específicos da sua tenancy.
- Gráfico atual = média dos últimos 5 minutos, atualizado a cada minuto.
- Gráfico histórico = últimos 30 dias.
- Os dados podem ser lidos pela Monitoring API e gerar alertas.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que o Inter-Region Latency Dashboard mede?
2. Os dados mostrados são da sua tenancy?
3. Qual é a diferença entre os dois gráficos? De quanto em quanto tempo o atual é atualizado?
4. Em que tipo de realm o dashboard não está disponível?
5. Cite dois casos de uso do dashboard.
## Referências
- Documentação oficial da OCI: link da página relacionada
