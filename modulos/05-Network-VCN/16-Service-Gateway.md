# Módulo 05 · Aula 16 — Service Gateway

> 📅 Data: 2026-12-20 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
Os serviços da Oracle (como o Object Storage) vivem na Oracle Services Network (OSN) e têm IPs públicos. Sem um Service Gateway, chegar até eles significa passar pela internet. O Service Gateway (SGW) cria um caminho privado: o tráfego vai pela rede interna da Oracle e nunca toca a internet, mesmo para VMs sem IP público.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  OSN (Oracle Services Network): a rede onde ficam os serviços da Oracle, como Object Storage, com faixas de IP públicas.

Com e sem Service Gateway

	Sem SGW	Com SGW
Caminho	Pela internet	Pela rede interna da Oracle
VM precisa de IP público?	Sim (ou de NAT)	❌ Não
Precisa de IGW ou NAT?	Sim	❌ Não
Dados expostos à internet?	Sim	❌ Não

Service CIDR Label (a transcrição diz "CIDR level", mas o nome certo é label)

É um rótulo de texto que representa todas as faixas de IP públicas de um serviço naquela região.
Exemplo da aula: OCI PHX Object Storage (Phoenix)
Por que usar: se a Oracle mudar os IPs do serviço, o rótulo se atualiza sozinho. Com IPs digitados à mão, você teria que ajustar rotas e regras de segurança manualmente.

Route table da subnet privada (a arquitetura da aula)

Destino	Target
0.0.0.0/0	NAT Gateway
OCI <região> Object Storage (service label)	Service Gateway

Os dois destinos se sobrepõem, mas o mais específico vence (aula 5.10). Por isso o tráfego para o Object Storage vai pelo SGW, não pelo NAT.

É regional: o SGW dá acesso aos serviços da Oracle na mesma região.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Este é exatamente o desenho ideal do backup do seu lab no Object Storage. Juntando as aulas, você tem a arquitetura completa:

Service Gateway → o backup vai pela rede da Oracle, sem tocar a internet
Route table com o service label OCI <região> Object Storage → SGW
Dynamic group com as VMs + policy (módulo 3) → as VMs gravam no bucket sem guardar chave nenhuma (instance principal)
Object-level IAM com target.object.name (aula 3.8) → cada VM grava só no próprio prefixo, sem poder sobrescrever nem apagar

Isso é um projeto de portfólio completo, unindo rede, IAM e segurança. Numa entrevista, ele mostra que você sabe conectar os conceitos, não só decorá-los. 🎯
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Acessar o Object Storage de forma privada, sem passar pela internet → Service Gateway. Essa é a resposta clássica.
Não precisa de IGW nem de NAT para usar o SGW, e a VM não precisa de IP público.
Na route table, o destino é um service CIDR label, não um CIDR comum como 0.0.0.0/0.
Vantagem do label: não precisa atualizar à mão quando os IPs do serviço mudam.
SGW é regional, ou seja, serve os serviços da mesma região.
Tráfego pela rede interna da Oracle = mais seguro, porque os dados não ficam expostos.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
O que é a Oracle Services Network?
Uma VM sem IP público, numa subnet sem IGW e sem NAT, consegue acessar o Object Storage? Como?
O que é um service CIDR label, e por que ele é melhor do que digitar os IPs à mão?
Uma route table tem 0.0.0.0/0 → NAT e Object Storage → SGW. Por onde vai o tráfego para o Object Storage?
Desenhe (em texto) como seria o backup das suas VMs usando SGW e dynamic group.
## Referências
- Documentação oficial da OCI: link da página relacionada