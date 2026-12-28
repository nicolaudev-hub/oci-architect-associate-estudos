# Módulo 11 · Aula 12 — Demo: Virtual Test Access Points

> 📅 Data: AAAA-MM-DD · ⏱️ Duração: XX min

## Resumo em 3 linhas
A demo cria um VTAP que espelha o tráfego da VNIC de uma instância para um Network Load Balancer já existente, cujos backends funcionam como coletores do tráfego. Dois detalhes importantes: o VTAP nasce parado (é preciso clicar em Start) e existe uma opção de prioridade que define se o tráfego espelhado compete em pé de igualdade com o tráfego de produção.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. O que já existia**
- Um Network Load Balancer ativo, com a saúde geral "OK"
- Dois servidores de backend nele, que fazem o papel de coletores do tráfego espelhado
- Um capture filter criado antes, para o VTAP

**2. Criar o VTAP:** Networking → Network Command Center → VTAP → Create

| Campo | Valor na demo |
|---|---|
| Nome | MyVTAPdemo |
| VCN | Sydney VCN |
| Tipo de origem | VNIC de uma instância (as outras opções: DB system, cluster de VMs Exadata, Load Balancer e Autonomous Data Warehouse) |
| Origem | A VNIC da VM na subnet pública |
| Tipo de destino | Network Load Balancer (fixo, não dá para mudar) |
| Destino | A subnet pública + o NLB |
| Capture filter | O que foi criado antes |

**3. Opções avançadas**

| Opção | O que é |
|---|---|
| Identificador VXLAN | Opcional. Se você não informar, a Oracle gera um |
| Tamanho máximo do pacote | Já vem preenchido |
| Priority mode | Se ativado, o tráfego espelhado tem a mesma importância que o tráfego de produção. Na demo, ficou desativado |

**4. Ligar o VTAP**
- O VTAP é criado no estado Stopped (parado)
- Start → o estado vira Running, e o tráfego da origem passa a ser espelhado para o NLB
- Ele continua rodando até você parar manualmente
- Para analisar os dados, os backends do NLB precisam ter um software especializado (como os IDS da aula anterior)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Repare num padrão que já apareceu antes: o VTAP nasce parado, assim como o túnel da VPN ficava "down" até o CPE ser configurado. Criar o recurso não é o mesmo que ele estar funcionando. Na prova e no dia a dia, vale sempre conferir o estado (status) depois de criar algo.

E, como o VTAP fica rodando até ser parado, num lab ele deve ser desligado assim que você terminar de testar, para não consumir recursos à toa.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O destino do VTAP é sempre um NLB, e esse campo vem travado.
- O identificador VXLAN é opcional, e a Oracle gera um se você não informar.
- Priority mode = o tráfego espelhado ganha a mesma prioridade do tráfego de produção.
- O VTAP é criado parado, e é preciso dar Start para ele começar a espelhar.
- Depois de ligado, ele só para quando você parar manualmente.
- A análise depende de software nos backends do NLB.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que tipos de origem o VTAP aceita?
2. Por que o campo de destino vem travado como Network Load Balancer?
3. O que acontece se você não informar o identificador VXLAN?
4. O que significa ativar o priority mode?
5. Em que estado o VTAP é criado? O que é preciso fazer para ele começar a espelhar o tráfego?
## Referências
- Documentação oficial da OCI: link da página relacionada
