# Módulo 10 · Aula 08 — Demo: zonas DNS privadas

> 📅 Data: 2026-12-28 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A demo mostra que toda VCN já vem com DNS privado funcionando: cada instância ganha um nome completo (FQDN) automático, resolvido pelo resolver da VCN através de zonas "protegidas" criadas pela própria OCI. Depois, cria uma zona privada própria com um nome qualquer (oci.guru, um domínio que nem existe na internet) e faz esse nome resolver para o IP de uma VM, só dentro da VCN.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **1. Os nomes automáticos (FQDN interno)**

| Recurso | Nome DNS |
|---|---|
| VCN | lbdemovcn.oraclevcn.com (derivado do nome da VCN, sem os underscores) |
| Subnet | <label-da-subnet>.lbdemovcn.oraclevcn.com |
| Instância | vm3.<label-da-subnet>.lbdemovcn.oraclevcn.com |

- Todo recurso tem um FQDN interno, montado assim: instância . subnet . VCN . oraclevcn.com
- Teste: do Cloud Shell (com rede privada) → ssh pelo FQDN da VM3 ✅ → da VM3, ping pelo FQDN da VM1 → responde com o IP privado 10.0.2.11 ✅

**2. Por trás dos nomes automáticos**
- VCN → DNS resolver: um motor de DNS dedicado à VCN
- Dentro do resolver → a default private view (o "contêiner" das zonas privadas)
- Dentro da view → as zonas protegidas, criadas automaticamente para a VCN e para cada subnet
- Dentro das zonas → registros A ligando cada FQDN ao IP privado da VM (um para a VM1, outro para a VM3)
- As zonas protegidas não podem ser apagadas: a tentativa dá erro de API

**3. Criar uma zona privada própria**
- Na private view do resolver → Create zone → oci.guru
- Numa zona privada, dá para usar qualquer nome: um que já pertence a alguém (oracle.com) ou até um domínio que não existe, porque não é preciso registrador
- Antes: ping oci.guru → não existe
- Na zona → Add record → tipo A → o IP de uma das VMs → Save → Review → Publish
- Depois: ping oci.guru → ✅ responde com o IP da VM (e ainda mostra o FQDN interno dela)
- Diferente das protegidas, esta zona pode ser apagada

**4. Os endpoints do resolver**
- Listening endpoint → permite que outras VCNs (pareadas local ou remotamente) e o on-premises consultem o DNS da sua VCN
- Forwarding endpoint → manda consultas para servidores DNS fora da VCN
- Os dois exigem regras configuradas
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Um cuidado com a liberdade de nomes da zona privada: se você criar uma zona privada chamada oracle.com, as VMs daquela VCN passam a consultar a sua zona, e não o oracle.com de verdade. Para a VCN, o site real "some". Isso se chama sobrepor (shadowing) um domínio, e pode quebrar atualizações e acessos sem você perceber.

Para o lab, prefira nomes internos que não existem na internet, como gps.lab.internal. Assim, os serviços do GPS podem se chamar pelo nome (osrm.lab.internal, backend.lab.internal) em vez de IPs fixos no código.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Toda VCN tem um nome DNS terminado em oraclevcn.com.
- FQDN de uma instância = instância.subnet.vcn.oraclevcn.com.
- Toda VCN tem um resolver com uma default private view.
- As zonas da VCN e das subnets são protegidas e não podem ser apagadas.
- Zona privada aceita qualquer nome, mesmo um domínio que não existe ou que é de outra pessoa, porque não precisa de registrador.
- Registro → Save → Review → Publish (igual à zona pública).
- Listening = recebe consultas de fora. Forwarding = envia consultas para fora.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Como é formado o FQDN interno de uma instância na OCI?
2. Que componente da VCN responde às consultas DNS internas? Onde ficam as zonas dele?
3. O que são as zonas protegidas? Dá para apagá-las?
4. Por que uma zona privada pode ter um nome como oci.guru, que não existe na internet?
5. Que risco existe ao criar uma zona privada com o nome de um domínio real, como oracle.com?
## Referências
- Documentação oficial da OCI: link da página relacionada
