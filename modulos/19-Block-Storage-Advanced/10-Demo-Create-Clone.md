# Módulo 19 · Aula 10 — Demo: criar um clone de Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
A demo clona um boot volume em poucos segundos: escolhe o volume, dá um nome e mantém (ou muda) o tamanho e o desempenho. O clone aparece no mesmo AD do volume de origem e, por ser um boot volume, já pode ser usado para criar uma instância nova. Diferente do backup, não há nenhuma etapa de restauração.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Onde iniciar o clone** (vale para block e boot volumes)

| Caminho | Como |
|---|---|
| Pela lista | Storage → Block Volumes (ou Boot Volumes) → Actions → Create clone |
| Pelos detalhes | Volume → aba Clones → Create clone |

**2. Configurar**
- Nome: clone-demo-from-bv-01 (a origem já fica registrada, mas vale colocar no nome)
- Compartment
- Tamanho e desempenho: Default (herda da origem) ou Custom (para aumentar o tamanho ou mudar os VPUs)
- Replicação: opcional
- Create clone

**3. Resultado**
- Pronto em menos de 20 segundos
- Fica no mesmo AD da origem
- Aparece na aba Clones do volume de origem e na lista de boot volumes
- Por ser um boot volume: Actions → Create instance

**Backup x Clone, na prática (19.5 e 19.7 x esta demo)**

| | Backup | Clone |
|---|---|---|
| Etapas para ter um volume utilizável | Criar o backup → restaurar | Uma só: criar o clone |
| Tempo | Mais demorado | Segundos (a cópia termina em segundo plano) |
| Onde pode ficar | Restaurado em qualquer AD, ou copiado para outra região | No mesmo AD da origem |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O clone de um boot volume é uma forma rápida de criar um "ambiente de teste" idêntico à VM de produção: clonar o boot volume da A1 → criar uma instância a partir do clone → testar a mudança ali. Se funcionar, você aplica na VM original. Se der errado, apaga a instância e o clone. Só lembre que, enquanto existirem, os dois contam na cota gratuita (de compute e de block storage).

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O clone pode ser criado pela lista de volumes ou pela aba Clones do volume.
- Funciona para block volumes e boot volumes.
- Default = herda o tamanho e o desempenho da origem. Custom = permite mudar.
- O clone fica no mesmo AD da origem.
- Clone de boot volume → pode criar uma instância diretamente.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. De que dois lugares do console dá para criar um clone?
2. O que acontece com o tamanho e o desempenho do clone se você escolher Default?
3. Em que AD o clone foi criado?
4. Quanto tempo o clone levou para ficar pronto?
5. O que dá para fazer diretamente com o clone de um boot volume?
## Referências
- Documentação oficial da OCI: link da página relacionada
