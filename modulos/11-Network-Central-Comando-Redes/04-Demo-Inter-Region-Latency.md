# Módulo 11 · Aula 04 — Demo: Inter-Region Latency

> 📅 Data: 2026-12-28 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A demo mostra o Inter-Region Latency Dashboard no console e compara os números dele com testes reais: um ping entre VMs de Sydney e Toronto, ligadas por remote peering, deu praticamente o mesmo valor do dashboard (cerca de 199 ms). A lição é que o dashboard é uma boa referência, mas a latência das suas próprias aplicações precisa ser testada por você.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **1. Onde fica:** Networking → Network Command Center → Inter-Region Latency

**2. Ler o dashboard**
- Uma matriz com a latência entre todos os pares de regiões
- Dica: em vez de rolar a tabela, digite as regiões nos dois campos (origem e destino)
- Exemplo: Bogotá ↔ Ashburn (o código da região de Ashburn é IAD) ≈ 87,62 ms

**3. Comparar com testes reais**

| Par de regiões | Dashboard | Ping real (IP privado, via remote peering) |
|---|---|---|
| Sydney → Toronto | 198,70 ms | ~199 ms |
| Toronto → Sydney | — | ~201 ms |
| Sydney → Melbourne | 12,5 ms | ~12,6 ms |

- O ping foi feito pelo IP privado, através do remote peering (o tráfego passa pelo backbone da OCI)
- Os valores reais ficaram um pouco acima do dashboard, mas muito próximos
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O teste da demo é exatamente o que você faria para validar um projeto de DR: subir uma VM em cada região, ligar as duas por remote peering (aulas 7.6 e 7.7) e medir com ping pelo IP privado.

Para medir com mais detalhe do que o ping, vale conhecer o mtr: ele mostra a latência e a perda de pacotes em cada salto do caminho, combinando ping e traceroute num comando só (mtr <IP>).


## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Caminho no console: Networking → Network Command Center → Inter-Region Latency.
- O dashboard mostra a latência de base entre as regiões, válida para os recursos dessas regiões em geral.
- Boa prática: testar a latência das suas próprias cargas (VMs, bancos, LBs), porque cada implantação tem características próprias.
- Os números do dashboard são uma referência (guideline): na demo, os testes reais ficaram ligeiramente acima.
- Regiões próximas têm latência baixíssima (Sydney ↔ Melbourne ≈ 12 ms). Regiões em continentes diferentes, bem alta (Sydney ↔ Toronto ≈ 199 ms).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde fica o Inter-Region Latency no console?
2. Por que a Oracle recomenda testar a latência das suas próprias cargas, além de olhar o dashboard?
3. Como a demo validou os números do dashboard?
4. Os valores reais ficaram acima ou abaixo do dashboard? O que isso significa?
## Referências
- Documentação oficial da OCI: link da página relacionada
