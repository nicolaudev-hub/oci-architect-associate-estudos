# Módulo 13 · Aula 16 — Demo: criar uma Capacity Reservation e lançar instâncias

> 📅 Data: 2026-12-29 · ⏱️ Duração: 13 min

## Resumo em 3 linhas
A demo cria uma capacity reservation com várias configurações de shape, cria uma instância que consome essa reserva e depois mostra como mexer nela: adicionar uma configuração nova, trocar o shape dentro da reserva, tirar uma instância da reserva e colocar uma instância comum dentro dela.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar a reserva:** Compute → Capacity Reservations → Create capacity reservation
- Nome: demo-reservation → compartment → availability domain (Phoenix tem 3 ADs → AD 1)
- Opção "default reservation for the AD": só aparece no compartment raiz (root). Se marcada, qualquer instância criada no AD com uma configuração compatível consome a reserva automaticamente

**2. Configurações de capacidade (Add capacity configurations)**
- Para cada configuração: fault domain (um específico ou "first available"), shape e quantidade

| Shape | Tipo | Quantidade |
|---|---|---|
| VM.Standard.E2.1 | Fixo (CPU e memória já definidos) | 2 |
| VM.Standard.E2.2 (2 OCPUs, 16 GB) | Fixo | 2 |
| VM.Standard.A1.Flex (3 OCPUs, 6 GB) | Flex (você escolhe OCPU e memória) | 4 |

- Create → a OCI verifica se há capacidade. Se houver, a reserva fica Active e esses recursos não são oferecidos a outros clientes

**3. Criar uma instância na reserva**
- Create instance → nome: cap01 → Placement → Advanced options → Capacity reservation → demo-reservation
- Se você escolher um AD sem reserva (AD 2), a opção fica desabilitada
- O shape já vem pré-selecionado com uma das configurações da reserva. Um shape que não está na reserva gera aviso de que não há capacidade reservada para ele
- Na A1.Flex, ao contrário do on demand, você não escolhe OCPU e memória livremente: só aparece o que foi reservado (3 OCPUs / 6 GB)

**4. Acompanhar o uso:** página da reserva → Capacity configurations → reserved capacity × used capacity → a instância cap01 aparece consumindo

**5. Mudar a reserva e as instâncias**

| Ação | Como |
|---|---|
| Adicionar uma configuração | Reserva → Add configuration (a demo adicionou A1.Flex 2 OCPUs / 12 GB × 2) |
| Trocar o shape dentro da reserva | Instância → Edit → escolher outra configuração da reserva |
| Tirar a instância da reserva | Edit → Advanced options → remover a capacity reservation → Save. Aí o shape fica livre, e o "used" da reserva volta para 0 |
| Colocar uma instância comum na reserva | Edit → Apply a capacity reservation. A OCI confere se o shape bate com alguma configuração |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare na tabela de reserved × used: é a mesma lógica de qualquer controle de custos em nuvem. Capacidade reservada e parada é dinheiro jogado fora (85% do preço), então empresas acompanham essa taxa de uso. Esse tipo de análise (FinOps) é uma conversa que costuma aparecer em entrevistas de cloud: "como você reduziria o custo desta conta?". Reservas sem uso são um dos primeiros lugares para olhar.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A cobrança começa assim que a reserva é criada, e só para quando ela é apagada.
- A reserva é por AD, e cada configuração pode escolher um fault domain.
- Uma reserva pode ter várias configurações (shapes fixos e flex diferentes).
- A "default reservation" do AD só pode ser marcada no compartment raiz, e é consumida automaticamente por instâncias compatíveis.
- Numa instância dentro da reserva, só estão disponíveis os shapes e tamanhos reservados.
- Uma instância pode entrar ou sair de uma reserva depois de criada (Edit).
- Em Capacity configurations aparecem a capacidade reservada e a usada.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que muda quando uma reserva é marcada como default para o AD? E onde essa opção aparece?
2. Uma reserva pode ter mais de um shape? Dê um exemplo.
3. Ao criar uma instância numa reserva com A1.Flex de 3 OCPUs / 6 GB, você pode escolher 4 OCPUs?
4. Como tirar uma instância de uma reserva? O que acontece com o "used capacity"?
5. Uma instância criada fora da reserva pode passar a usá-la? Qual é a condição?
6. Quando a cobrança de uma reserva começa e quando termina?
## Referências
- Documentação oficial da OCI: link da página relacionada
