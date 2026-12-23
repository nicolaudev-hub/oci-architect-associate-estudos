# Módulo 07 · Aula 16 — Demo: Site-to-Site VPN - Parte 1

> 📅 Data: 2026-12-22 · ⏱️ Duração: 15 min

## Resumo em 3 linhas
A demo monta uma VPN Site-to-Site completa usando só a OCI: um compartment "on-premises" simula o data center (uma VCN com uma VM rodando Libreswan como CPE e uma VM "ping machine"), e um compartment "OCI" recebe a VCN de verdade, com DRG e a conexão IPSec. A parte 1 cria tudo do lado da OCI. Os túneis ficam "down" até o Libreswan ser configurado, o que fica para a parte 2.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O cenário**

    Compartment "on-premises"                       Compartment "OCI"
    VCN /24                                         OCI_VCN 172.17.0.0/16
    ├── subnet pública: VM Libreswan (CPE) ══ IPSec ══ OCI_DRG
    └── subnet privada: PingVM

**1. Preparar a VM do CPE (Libreswan)**
- Instância → Networking → VNIC → Edit → Skip source/destination check ✅
- Por quê? Por padrão, a OCI descarta pacotes que não são endereçados à própria VM. Como o CPE vai repassar tráfego de outras máquinas (como um roteador), essa checagem precisa ser desligada.
- Anotar o IP público e o IP privado do CPE

**2. Criar o objeto CPE (no compartment OCI)**
- Nome: LibreSwan → IP: o IP público da VM → Vendor: Libreswan → versão mais recente
- A OCI mostra um passo a passo de configuração e templates para o Libreswan: ipsec.conf, o arquivo de secrets e os arquivos do ipsec.d

**3. Criar a VCN da OCI**
- Pelo wizard "VCN with internet connectivity" → OCI_VCN → CIDR trocado para 172.17.0.0/16, ajustando também os CIDRs das subnets
- O outro wizard, "Add internet connectivity and site-to-site VPN to a VCN", exige uma VCN já existente, de preferência já com DRG. O instrutor recomenda fazer o processo manualmente algumas vezes antes de usar esse wizard.

**4. DRG + attachment**
- Create DRG → OCI_DRG → VCN attachment com a OCI_VCN

**5. Criar a conexão IPSec**
- Networking → Customer Connectivity → Site-to-Site VPN → Create
- Nome: OCI_VPN → CPE: LibreSwan → DRG: OCI_DRG
- Static routes to on-premises network: o CIDR da VCN que simula o on-premises (sem espaços)
- Para cada túnel (T1 e T2): IKEv2, roteamento estático, e nas opções avançadas as configurações personalizadas de fase 1 e fase 2 ficam desligadas
- Resultado: a conexão fica Available, mas os túneis aparecem "Down"
- Anotar o IP público da Oracle de cada túnel (vão ser usados na configuração do Libreswan)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Dois pontos se ligam direto ao que você já viu:

1. O IP privado do CPE foi anotado por um motivo: na OCI, o IP público de uma VM é traduzido (NAT 1:1) para o IP privado dela. Então, do ponto de vista do IPSec, o CPE está atrás de um NAT, e o identificador IKE vai precisar ser o IP privado. É exatamente a regra da aula 7.14 aparecendo na prática.

2. Essa demo dá para reproduzir no seu lab: são duas VCNs na mesma região, uma VM pequena para o Libreswan e uma para o ping, e a VPN Site-to-Site em si é gratuita. É um projeto de portfólio forte (VPN IPSec, roteamento, CPE em Linux), mas confira antes se as VMs cabem no Always Free.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A ordem dos recursos: objeto CPE → VCN → DRG + attachment → conexão IPSec.
- "Static routes to on-premises network" = o CIDR da rede on-premises que a OCI deve alcançar pela VPN.
- Cada túnel tem o seu IP público do lado Oracle, e ambos vão para a configuração do CPE.
- Os túneis ficam "Down" até o CPE estar configurado. Criar a conexão na OCI é só metade do trabalho.
- Skip source/destination check é obrigatório em qualquer VM que funcione como roteador (CPE, NAT instance, firewall).
- O objeto CPE com o vendor selecionado gera o template de configuração do equipamento.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que foi preciso ativar o "skip source/destination check" na VM do Libreswan?
2. Em que ordem os recursos foram criados do lado da OCI?
3. O que vai no campo "static routes to on-premises network"?
4. Por que os túneis aparecem "Down" logo depois de criados?
5. Por que o IP privado do CPE também foi anotado, se o objeto CPE usa o IP público?
## Referências
- Documentação oficial da OCI: link da página relacionada
