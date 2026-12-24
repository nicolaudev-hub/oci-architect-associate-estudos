# Módulo 09 · Aula 15 — Demo: Web Application Acceleration

> 📅 Data: 2026-12-24 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A demo liga o Web Application Acceleration ao Load Balancer público da demo 9.8 e mostra o cache funcionando na prática: antes, as requisições alternavam entre VM1 e VM3 (round robin). Depois, a página passa a vir sempre da mesma VM, porque a resposta está guardada no cache. Ela também ensina por onde se adiciona o WAA a um LB que já existe e a ordem certa para removê-lo.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Onde o WAA aparece**
- Na criação de um LB existe a opção de web application acceleration (e de web application firewall), mas ela só funciona se já houver uma política criada
- Depois que o LB existe, não dá para adicionar o WAA pela tela do LB. O caminho é criar a política e associá-la ao LB a partir do WAA

**2. Criar a política**
- Networking → Web Application Acceleration → Create policy → Demo_WAA
- Regra entre as opções:
  - Ligou o cache → a compressão liga junto automaticamente
  - Dá para desligar a compressão e manter o cache
  - Não dá para ter compressão sem cache
- Escolhido: cache + compressão
- A acceleration pode ser criada junto ou depois. A demo criou depois

**3. O "antes"**
- Abrindo o IP do LB no navegador: VM3, VM1, VM3, VM1... (round robin)

**4. Criar a acceleration (a ligação com o LB)**
- Na política → Create acceleration → Demo_Acceleration
- Escolher o compartment do LB (pode ser diferente) e o LB: demo load balancer

**5. O "depois"**
- Com a acceleration ativa, a página passa a vir sempre da mesma VM a cada atualização
- Por quê? O WAA funciona como um reverse proxy gerenciado na frente do LB. Ele guarda a resposta que recebeu e entrega a mesma para todos, até o cache expirar

**6. Métricas e logs**
- A acceleration mostra métricas como requisições HTTP e tempo de resposta
- Para ativar os logs, é preciso um log group criado antes (que pode estar em outro compartment)

**7. Remover o WAA**
- Primeiro apagar a acceleration. A política não pode ser apagada enquanto estiver ligada a um LB
- Depois apagar a política
- Resultado: o LB volta a atender direto, e a alternância VM1/VM3 volta
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O efeito "sempre a mesma VM" é um ótimo teste para provar que um cache está funcionando, e serve para qualquer cache, não só para o WAA: se o conteúdo deveria variar e parou de variar, a resposta está vindo do cache. É o mesmo raciocínio que você usou na demo do Service Gateway (comparar o antes e o depois para provar o caminho do tráfego).

O mesmo efeito também mostra o risco da aula anterior: se aquela página tivesse dados de um usuário específico, todos passariam a ver os dados dele. Por isso páginas dinâmicas não vão para o cache.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Num LB já existente, o WAA é adicionado criando uma acceleration na política, e não pela tela do LB.
- Compressão exige cache. Cache sem compressão é permitido.
- Acceleration = o vínculo entre a política e o LB, e o LB pode estar em outro compartment.
- O WAA atua como um reverse proxy na frente do LB.
- Para remover: apagar a acceleration antes de apagar a política.
- Logs exigem um log group criado antes.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Como você adiciona o WAA a um Load Balancer que já existe?
2. Dá para ativar só a compressão, sem o cache? E só o cache?
3. Por que, depois de ativar o WAA, a página passou a vir sempre da mesma VM?
4. Em que ordem o WAA deve ser removido? Por quê?
5. O que é preciso ter criado antes para ativar os logs do WAA?
## Referências
- Documentação oficial da OCI: link da página relacionada
