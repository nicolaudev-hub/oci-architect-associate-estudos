# Módulo 13 · Aula 02 — Visão geral do serviço de Compute

> 📅 Data: 2026-12-29 · ⏱️ Duração: 2 min

## Resumo em 3 linhas
O Compute da OCI é o serviço que cria e gerencia as máquinas (chamadas de instâncias), e serve de base para muitos outros serviços da OCI. As instâncias podem ser bare metal (um servidor físico inteiro, só seu) ou máquinas virtuais (que rodam sobre um servidor físico), e o "tamanho" de cada uma é definido pelo shape.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que o Compute faz:** provisiona e gerencia os hosts de computação (as instâncias). É a fundação de outros serviços da OCI.

**Shape:** um modelo que define quantas OCPUs, quanta memória e quais outros recursos a instância recebe. A OCI tem shapes para várias necessidades de computação e de aplicação.

**Bare metal × máquina virtual**

| Tipo | O que é |
|---|---|
| Bare metal | Acesso a um servidor físico dedicado, inteiro só seu |
| Máquina virtual (VM) | Um ambiente de computação independente que roda em cima do hardware físico (bare metal) |

**O que se perde ao terminar uma instância**

| Onde está o dado | Ao terminar (terminate) a instância |
|---|---|
| Nos discos locais da instância | ❌ Perdido |
| Nos volumes anexados à instância | ✅ Mantido |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
- A sua A1 tem um shape flexível Ampere com 4 OCPUs e 24 GB de RAM, e as E2 Micro são shapes AMD do Always Free.
- A diferença entre disco local e volume anexado importa para o GPS: os mapas e os dados que você está copiando para a A1 ficam no boot volume dela. Se um dia você precisar recriar a instância, vale ter esses dados num block volume separado (ou com backup), para não precisar baixar e processar tudo de novo. Os volumes devem aparecer num módulo mais à frente.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Instância = o host de computação provisionado pelo Compute.
- Shape = o modelo de OCPUs + memória + outros recursos.
- Bare metal = servidor físico dedicado. VM = roda sobre o hardware físico.
- Terminou a instância: o que está nos discos locais se perde, e o que está nos volumes anexados fica.
- Fora da aula, mas costuma cair: nas instâncias x86 (Intel e AMD), 1 OCPU = 1 núcleo físico = 2 vCPUs. Nas Ampere (ARM), como a sua A1, 1 OCPU = 1 núcleo = 1 vCPU.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é um shape?
2. Qual é a diferença entre uma instância bare metal e uma máquina virtual?
3. Ao terminar uma instância, o que acontece com os dados nos discos locais? E nos volumes anexados?
4. Quantas OCPUs e quanta memória tem a sua A1? Ela é bare metal ou VM?
## Referências
- Documentação oficial da OCI: link da página relacionada
