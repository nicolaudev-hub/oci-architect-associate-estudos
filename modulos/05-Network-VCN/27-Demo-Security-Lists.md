# Módulo 05 · Aula 27 — Demo Security Lists

> 📅 Data: 2026-12-20 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A demo publica um Apache usando security list em vez de NSG. Ela mostra as regras exatas da security list padrão, confirma que tudo é bloqueado por padrão e repete a lição da demo do NSG: o firewall da VM também precisa ser liberado.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| As regras da security list padrão (detalhadas)

Ingress (entrada)

Origem	Protocolo	Para quê
0.0.0.0/0	TCP 22	SSH de qualquer lugar ⚠️
0.0.0.0/0	ICMP tipo 3, código 4	Mensagens de fragmentação ("fragmentation needed")
CIDR da VCN	ICMP tipo 3	Destination Unreachable dentro da VCN

Egress (saída): 0.0.0.0/0, todos os protocolos → tudo liberado para sair.

🔑 Passo a passo da demo

1. Subir o Apache na public01

bash
sudo dnf install -y httpd
sudo vim /var/www/html/index.html          # "Welcome to Public 01 server"
curl 10.0.2.74                             # ❌ connection refused (serviço parado)
sudo systemctl enable --now httpd
curl 10.0.2.74                             # ✅ funciona localmente

2. Testar pelo IP público → ❌ falha. A security list padrão só libera a 22 e o ICMP. Na OCI, tudo é negado, a não ser que uma regra permita.

3. Criar uma security list nova, sem mexer na padrão

Nome: web
Ingress stateful (a opção "stateless" fica desmarcada) → 0.0.0.0/0 → TCP → portas de destino 80,443
Detalhe: uma regra com 80,443 (portas separadas por vírgula) vira duas regras depois de criada. Se fosse uma faixa (80-443), ficaria uma só.

4. Associar a security list à subnet

Subnet pública → Security → Add Security List → web
A subnet passa a ter duas security lists: a padrão + a web

5. Liberar o firewall da VM

bash
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --reload

6. Testar pelo IP público → ✅ "Welcome to Public 01 server"|  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Repare no "connection refused" do passo 1: é exatamente a linha da tabela de troubleshooting que montamos na aula 5.19. A rede chegou, mas nenhum serviço estava escutando na porta. Ver isso acontecer numa demo real é a melhor forma de fixar:

Refused → suba o serviço
Timeout → libere a rede (security list, NSG, firewall)

Para o seu lab, as duas demos (5.25 e 5.27) mostram os dois caminhos para publicar o GPS:

Security list web → libera para toda a subnet
NSG-WEB → libera só na VNIC da A1 ✅ (menor privilégio, o mais indicado)
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Na OCI, o padrão é negar tudo. Só passa o que uma regra Allow permitir.
Conheça as regras da security list padrão: SSH 22 de qualquer lugar, ICMP de fragmentação e ICMP destination unreachable da VCN. Egress: tudo liberado.
Toda subnet tem pelo menos uma security list.
Boa prática: não alterar a padrão, e criar uma security list nova e específica (web) e adicioná-la à subnet.
Portas separadas por vírgula viram regras separadas. Uma faixa vira uma regra só.
Uma subnet pode ter várias security lists (até 5), e as regras delas se somam.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quais são as 3 regras de ingress da security list padrão? E a de egress?
Por que o primeiro curl local deu "connection refused"? Que tipo de problema é esse?
Por que o site não abriu pelo IP público, mesmo com o Apache rodando?
O que acontece quando você cria uma regra com as portas 80,443?
Por que o instrutor criou uma security list nova em vez de editar a padrão?
## Referências
- Documentação oficial da OCI: link da página relacionada