# Módulo 10 · Aula 07 — Zonas DNS privadas

> 📅 Data: 2026-12-28 · ⏱️ Duração: 14 min

## Resumo em 3 linhas
O Private DNS é a terceira opção de DNS dentro de uma VCN, e a mais completa: ele resolve nomes dentro da VCN, entre VCNs diferentes e entre a VCN e a rede on-premises. A aula apresenta a estrutura em camadas dele (resolver → views → zonas → registros) e os endpoints que permitem conversar com servidores DNS fora da VCN.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **As 3 opções de DNS para as instâncias de uma VCN** (configuradas por subnet, nas DHCP options)

| Opção | O que resolve |
|---|---|
| Internet and VCN Resolver (padrão) | Nomes públicos da internet + nomes das instâncias da mesma VCN |
| Custom resolver | Um servidor DNS escolhido por você: na internet, dentro da VCN ou no on-premises |
| Private DNS | Nomes dentro da VCN, entre VCNs, e entre a VCN e o on-premises (ou outra rede privada) |

Antes do Private DNS, resolver nomes entre VCNs exigia montar uma solução própria.

**Os recursos do Private DNS**

| Recurso | O que é |
|---|---|
| Zona privada | Contém os dados de DNS (os registros) |
| View | Uma coleção de zonas privadas. Cada zona pertence a uma única view |
| Resolver | A configuração que responde às consultas DNS de dentro da VCN. As views associadas a ele definem quais zonas e registros valem para a resposta |
| Registros | A (nome → IPv4), AAAA (nome → IPv6), PTR (o inverso: IP → nome), entre outros |
| Resolver endpoints | A entrada e a saída de consultas DNS da VCN. Cada endpoint consome um IP privado e tem uma VNIC própria |

**A hierarquia (o mais importante da aula)**

    Resolver
     └── Views
          └── Zonas
               └── Registros

**Os dois tipos de resolver endpoint**

| Endpoint | Função |
|---|---|
| Listening (listener) | Responde a consultas que vêm de fora da VCN ou da OCI |
| Forwarding (forwarder) | Usa regras para redirecionar consultas para outros servidores DNS |

**Exemplo: on-premises ligado à VCN por VPN**

    VM on-premises ──consulta um nome da OCI──► LISTENER (na VCN) → responde
    VM na VCN ──consulta um nome do on-premises──► FORWARDER (na VCN) → repassa ao DNS do on-premises

  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Você já usa o resolver padrão sem perceber: dentro da VCN, cada instância ganha um nome completo (FQDN) no formato nome-da-instância.label-da-subnet.label-da-vcn.oraclevcn.com, montado a partir dos DNS labels da VCN e da subnet (aula 5.7). Teste numa VM:

    hostname -f
    cat /etc/resolv.conf

O primeiro mostra o nome completo da VM, e o segundo mostra qual resolver ela está usando. Na OCI, ele aponta para o resolver da VCN.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- As 3 opções: Internet and VCN Resolver (padrão), custom resolver e Private DNS.
- Private DNS resolve dentro da VCN, entre VCNs e entre a VCN e o on-premises.
- Hierarquia: resolver → views → zonas → registros.
- Cada zona pertence a uma única view.
- Listener = responde às consultas que vêm de fora. Forwarder = encaminha consultas para outros servidores DNS.
- Os endpoints consomem IPs privados, com uma VNIC por endpoint.
- Registro PTR = resolução reversa (IP → nome).

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as 3 opções de DNS para as instâncias de uma VCN? Qual é a padrão?
2. O que o Private DNS consegue resolver que o resolver padrão não consegue?
3. Descreva a hierarquia do Private DNS: resolver, view, zona e registro.
4. Qual é a diferença entre o listening endpoint e o forwarding endpoint?
5. Uma VM no on-premises precisa resolver o nome de uma VM da OCI. Qual endpoint entra em ação?
## Referências
- Documentação oficial da OCI: link da página relacionada
