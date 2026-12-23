# Módulo 07 · Aula 17 — Demo: Site-to-Site VPN - Parte 2

> 📅 Data: 2026-12-22 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A parte 2 faz a outra metade da VPN: transformar a VM do on-premises num roteador IPSec com o Libreswan. São três arquivos de configuração (parâmetros do kernel, secrets e a configuração dos túneis), um restart do serviço e uma rota apontando a rede da OCI para as interfaces dos túneis. Depois de um erro de digitação corrigido, os dois túneis ficam "Up".

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Instalar o Libreswan na VM do CPE**
- SSH pelo Cloud Shell, usando o IP público da VM
- Instalar o Libreswan (no Oracle Linux, algo como: sudo dnf install -y libreswan)

**2. Ajustar o kernel para a VM funcionar como roteador**
- Ver as interfaces com ip a e achar a interface de rede da VM (o template usa um "x" no nome, que precisa ser trocado pelo número certo; na demo, 6)
- Colar os parâmetros do template no arquivo de configuração do sysctl
- Esses parâmetros ajustam o kernel para a VPN funcionar, por exemplo liberando o encaminhamento de pacotes entre interfaces (ip_forward)
- Aplicar as mudanças (sysctl -p)

**3. Criar o arquivo de secrets**
- Preenchido com: o IP do CPE, o IP público de cada túnel do lado Oracle e o shared secret (PSK) de cada túnel
- O mesmo CPE vale para os dois túneis

**4. Criar o arquivo de configuração dos túneis (no ipsec.d)**
- Preenchido com: o IP privado da VM, o IP público da VM e o IP de cada túnel (T1 e T2)
- O resto do template fica igual

**5. Reiniciar e rotear**
- ipsec restart
- Uma rota para a rede da OCI (172.17.0.0/16) saindo pelas interfaces vti1 e vti2, que são as interfaces virtuais dos dois túneis

**6. Troubleshooting ao vivo**
- Os túneis não subiram de primeira
- Causa: faltava um espaço no arquivo de secrets, que o template exige
- Depois de corrigir → os 2 túneis "Up" ✅
- O ping entre as duas pontas fica para o próximo vídeo
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Repare no erro da demo: um único espaço faltando derrubou a VPN inteira. Em arquivos de configuração do Linux, formato importa tanto quanto conteúdo. Dois hábitos que evitam isso:
- copiar do template e só trocar os valores, sem redigitar a linha
- antes de reiniciar, comparar o seu arquivo com o template, linha por linha (no terminal, o comando diff ajuda)

É o mesmo cuidado que você já precisou ter com o docker-compose.yml do Grafana, em que a mudança não aplicou porque o arquivo não tinha sido salvo no nano.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Os túneis só sobem quando os dois lados estão configurados: a OCI (objeto CPE + conexão IPSec) e o CPE (Libreswan).
- O CPE precisa dos dados de cada túnel: o IP público da Oracle + o shared secret.
- Os templates de configuração vêm da própria OCI, gerados pelo vendor escolhido no objeto CPE.
- Cada túnel vira uma interface virtual no CPE (vti1 e vti2), e a rota para a OCI usa as duas, aproveitando a redundância.
- O IP privado do CPE entra na configuração porque, na OCI, o IP público é NAT do privado (a regra do identificador IKE da aula 7.14).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que foi preciso alterar parâmetros do kernel na VM do Libreswan?
2. Que informações vão no arquivo de secrets?
3. O que são as interfaces vti1 e vti2?
4. Para onde aponta a rota criada no CPE, e por que ela usa as duas interfaces?
5. Qual foi o erro que impediu os túneis de subirem na demo?
## Referências
- Documentação oficial da OCI: link da página relacionada
