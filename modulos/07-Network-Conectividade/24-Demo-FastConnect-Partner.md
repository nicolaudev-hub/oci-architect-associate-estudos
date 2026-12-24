# Módulo 07 · Aula 24 — Demo: FastConnect Partner

> 📅 Data: 2026-12-23 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
A demo cria um virtual circuit FastConnect com um Oracle partner (Megaport) e leva o status de "Pending Partner" até "BGP Up". Ela configura só o primeiro trecho, da OCI até a rede do partner. O segundo trecho, do partner até o on-premises, é configurado no console do próprio partner.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O cenário**

    VCN ── DRG ── virtual circuit (FastConnect) ── rede do partner (Megaport) ── [on-premises: configurado no console do partner]

**1. O que já existia:** um DRG (demo DRG) com a VCN já ligada (VCN attachment), mas ainda sem virtual circuit

**2. Criar o FastConnect**
- Networking → Customer Connectivity → FastConnect → Create FastConnect → FastConnect Partner (o Direct fica para outra demo)
- Virtual circuit não redundante → a OCI mostra um aviso, porque a boa prática é configurar virtual circuits redundantes
- Nome: DemoFastConnect → Partner: Megaport → Tipo: virtual circuit privado → DRG: demo DRG
- Banda provisionada: 1 Gbps (o mínimo)

**3. Os IPs de peering BGP (uma rede /30)**
- Uma rede /30 = 4 IPs, dos quais 2 são usáveis: .1 e .2 (o .0 é a rede e o .3 é o broadcast)
- Um IP para o lado do cliente e outro para o lado da Oracle, só para a sessão BGP entre os dois roteadores
- Se precisar de outra rede, a próxima /30 começa no .4 (com .5 e .6 usáveis)

**4. Os ASNs**
- Customer BGP ASN → aqui, o ASN do Megaport
- O ASN da Oracle → 31898 (aula 6.7)

**5. Partner service key: depende do partner**

| Partner | Como funciona |
|---|---|
| Microsoft Azure (ExpressRoute) | A configuração começa no partner, que gera uma service key. Você cola essa chave na OCI |
| Megaport | O contrário: você leva o OCID do virtual circuit da OCI para o partner |

**6. Criar e acompanhar o status**
- Create → status "Pending Partner"
- Copiar o OCID do virtual circuit e colar no console do Megaport
- Status: Pending Partner → Provisioning → Provisioned
- Por último, o estado do BGP IPv4 muda para "Up" (é a etapa que leva mais tempo)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Repare na diferença entre a /30 desta demo e a /30 da aula 6.8:
- Numa rede comum (como este link BGP), uma /30 tem 4 IPs e 2 usáveis.
- Numa subnet da OCI, uma /30 tem só 1 IP usável, porque a OCI reserva 3 (rede, gateway e broadcast).

O link BGP não é uma subnet da OCI, então vale a regra clássica de redes. É o tipo de detalhe que mostra que você entende o porquê, e não só a regra decorada.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- No console: FastConnect Partner ou FastConnect Direct.
- Virtual circuit não redundante gera um aviso. Boa prática = redundância.
- Banda mínima: 1 Gbps.
- Os IPs de peering BGP usam uma rede /30, com 2 IPs usáveis (um para cada lado).
- Os status em ordem: Pending Partner → Provisioning → Provisioned, e depois o BGP "Up".
- Alguns partners (como o Azure) exigem uma partner service key, gerada do lado deles. Outros (como o Megaport) recebem o OCID da OCI.
- Na OCI, a parte de FastConnect com partner termina na rede do partner. O trecho até o on-premises é configurado com o partner.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que trecho da conexão a demo configurou, e onde se configura o trecho até o on-premises?
2. Por que os IPs de peering BGP usam uma rede /30? Quantos IPs dela são usáveis?
3. Que ASNs são informados na criação do virtual circuit?
4. Qual é a diferença entre o fluxo do Azure (partner service key) e o do Megaport?
5. Em que ordem o status do virtual circuit muda até a conexão ficar pronta?
## Referências
- Documentação oficial da OCI: link da página relacionada
