# Módulo 14 · Aula 09 — Oracle Cloud Agent

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
O Oracle Cloud Agent é um processo leve que roda dentro da instância e gerencia plugins. São esses plugins que fazem a ponte entre a VM e os serviços da OCI: coletam métricas, instalam atualizações, permitem rodar comandos remotamente e dão acesso pelo Bastion. Ele já vem instalado nas platform images atuais.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que é**
- Processo leve que gerencia plugins nas instâncias de Compute
- Vem instalado por padrão nas platform images atuais
- Em outras imagens suportadas, pode ser instalado manualmente

**3 condições para um plugin funcionar**
1. O Oracle Cloud Agent está instalado na instância
2. O plugin está habilitado (enabled)
3. O plugin está em execução (running)

**Exemplos de plugins**

| Plugin | Para que serve |
|---|---|
| Bastion | Necessário para usar o OCI Bastion, que dá acesso seguro, restrito e com tempo limitado a recursos sem endpoint público |
| OS Management (OSMS / OS Management Hub) | Gerencia patches e atualizações do sistema operacional |
| Compute Instance Run Command | Executa scripts dentro da instância pelo recurso Run Command |
| Compute Instance Monitoring | Coleta as métricas de desempenho (CPU, memória, disco, rede) que aparecem no console |

- Os plugins podem ser habilitados e desabilitados na aba Oracle Cloud Agent da instância  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O plugin Bastion conversa com uma pendência sua: tirar a regra de SSH 0.0.0.0/0 da security list. Com o OCI Bastion, você acessa as VMs por SSH sem deixar a porta 22 aberta para a internet, e cada sessão tem duração limitada. Outra opção, que você já conhece, é o Tailscale.

Vale também conferir as suas VMs: Instância → aba Oracle Cloud Agent → veja quais plugins estão habilitados. Se as métricas de CPU e memória aparecem no console, o plugin Compute Instance Monitoring está funcionando. Dentro da VM, dá para ver o serviço com:

    sudo systemctl status oracle-cloud-agent

(no Ubuntu, o agente costuma vir como snap, e o comando muda para snap services oracle-cloud-agent)
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O Oracle Cloud Agent gerencia plugins. Quem faz o trabalho são os plugins.
- Para um plugin funcionar: agente instalado + plugin habilitado + plugin rodando.
- Já vem nas platform images atuais. Nas outras imagens suportadas, instala manualmente.
- Bastion exige o plugin Bastion. OS Management exige o plugin OS Management. Run Command exige o plugin Run Command.
- Bastion = acesso seguro e temporário a recursos sem IP público.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é o Oracle Cloud Agent e qual é a relação dele com os plugins?
2. Quais são as três condições para um plugin funcionar?
3. Para que serve o OCI Bastion, e o que ele exige na instância?
4. Que plugin é necessário para gerenciar patches pelo OS Management?
5. O agente vem instalado em todas as imagens? O que fazer quando não vem?
## Referências
- Documentação oficial da OCI: link da página relacionada
