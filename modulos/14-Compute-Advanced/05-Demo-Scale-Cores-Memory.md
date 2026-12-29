# Módulo 14 · Aula 05 — Demo: escalar cores e memória de uma instância

> 📅 Data: 2026-12-29 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A demo faz uma escalabilidade vertical na prática: uma instância flex passa de 1 OCPU / 12 GB para 4 OCPUs / 24 GB pelo Edit. A instância reinicia, volta com a nova configuração, e a banda de rede sobe junto com as OCPUs.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Ver a configuração atual:** Instância → Details → Shape configuration → 1 OCPU e 12 GB

**2. Editar:** Actions → More actions → Edit
- Nessa tela também dá para mudar o nome e o fault domain (a transcrição diz "default domain")
- Shape → OCPUs: 1 → 4 → Memória: 12 → 24 GB

**3. Salvar:** Save changes → aviso de reboot → Reboot instance
- A instância para, a configuração é atualizada e ela liga de novo

**4. Conferir**

| | Antes | Depois |
|---|---|---|
| OCPUs | 1 | 4 |
| Memória | 12 GB | 24 GB |
| Banda de rede | Menor | Maior (acompanha as OCPUs) |

**Shapes fixos x flex**
- Na demo, foi um shape flex (você escolhe OCPU e memória livremente)
- Com um shape fixo, dá para mudar para um flex, ou para um fixo maior ou menor, desde que seja da mesma arquitetura (x86 → x86, ARM → ARM)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
1 OCPU / 12 GB → 4 OCPUs / 24 GB é praticamente a sua A1 Always Free: o limite gratuito é de 4 OCPUs e 24 GB no total para as instâncias A1. Então essa demo é exatamente o que você faria para dar todos os recursos gratuitos para uma única A1.

E repare no "mesma arquitetura": é a confirmação formal de por que a migração do GPS da E2 (x86) para a A1 (ARM) não pode ser feita mudando o shape, e precisa do caminho com Docker.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Caminho: Instância → More actions → Edit → shape.
- No shape flex, você muda as OCPUs e a memória separadamente.
- Salvar com a instância ligada exige confirmar o reboot.
- A banda de rede acompanha as OCPUs.
- De shape fixo, dá para ir para um flex ou para outro fixo, desde que a arquitetura seja a mesma.
- Não dá para trocar de arquitetura escalando (x86 → ARM). Para isso, é preciso criar uma instância nova.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é o caminho no console para mudar as OCPUs e a memória de uma instância?
2. O que acontece depois de clicar em Save changes numa instância ligada?
3. Além das OCPUs e da memória, o que mudou na demo?
4. Com um shape fixo, quais são as opções de escala?
5. Dá para mudar uma instância de x86 para ARM pelo Edit shape? Por quê?
## Referências
- Documentação oficial da OCI: link da página relacionada
