# Módulo 05 · Aula 25 — Demo Network Security Groups

> 📅 Data: 2026-12-20 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
A demo cria um NSG liberando a porta 80, sobe um Apache numa VM e mostra que o site só abre depois que o NSG é associado à VNIC. Ela também confirma na prática o ponto da aula 5.22: as regras da security list e do NSG somam, ou seja, vale a união delas.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  1. Ponto de partida

A VCN tem security list padrão, que libera a porta 22, mas não a 80
Nenhum NSG existe ainda (não há NSG padrão)

2. Criar o NSG

VCN → Network Security Groups → Create → demoNSG
Regra stateful, ingress: source CIDR 0.0.0.0/0 → TCP → porta de destino 80
Na aba VNICs do NSG: vazia, porque ainda não está associado a nada

3. Criar a VM na subnet pública, com IP público e chave SSH

4. Instalar o Apache (Oracle Linux). A transcrição não mostra os comandos, mas costumam ser estes:

bash
sudo dnf install -y httpd                         # instala o Apache
sudo systemctl enable --now httpd                 # inicia e ativa no boot
sudo firewall-cmd --permanent --add-service=http  # libera a 80 no firewall LOCAL
sudo firewall-cmd --reload                        # aplica a regra

⚠️ O instrutor também abriu a porta no firewall da própria VM. Sem isso, nem o NSG resolveria.

5. Teste 1 → acessar o IP público no navegador → ❌ não abre (o NSG não está associado)

6. Associar o NSG → Instância → VNIC primária → Edit → NSG: demoNSG → salvar

7. Teste 2 → ✅ a página abre

8. Conferir → demoNSG → VNICs → agora aparece a VNIC da VM  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Esta demo é o ensaio exato do que você vai fazer para publicar o GPS com o Caddy na A1:

Demo	Seu lab
Apache na porta 80	Caddy nas portas 80 e 443
firewall-cmd (Oracle Linux)	iptables (Ubuntu)
demoNSG	NSG-WEB
Associar à VNIC da VM	Associar só à VNIC da A1

Quando chegar a hora, siga a ordem: (1) serviço rodando → (2) firewall da VM → (3) NSG criado → (4) NSG associado → (5) testar de fora.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
A security list não tinha a porta 80, mas o NSG tinha → o tráfego passou. Isso prova a união das regras: basta uma das duas permitir.
Criar o NSG não basta, é preciso associá-lo à VNIC. É a mesma lógica do "gateway sem rota" das aulas anteriores.
Não existe NSG padrão, então o primeiro passo é sempre criá-lo.
Dá para associar o NSG a uma VM que já existe, editando a VNIC.
O firewall da VM é outra camada. Mesmo com a nuvem liberada, a porta precisa estar aberta no sistema operacional.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Por que o site não abriu no primeiro teste, se o NSG já tinha a regra da porta 80?
A security list não liberava a porta 80, e mesmo assim o site abriu no segundo teste. O que isso mostra?
Além do NSG, que outra camada precisou ser liberada para o Apache funcionar?
Como você associa um NSG a uma instância que já existe?
## Referências
- Documentação oficial da OCI: link da página relacionada