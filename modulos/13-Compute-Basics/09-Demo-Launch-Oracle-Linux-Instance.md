# Módulo 13 · Aula 09 — Demo: criar e acessar uma instância Oracle Linux

> 📅 Data: 2026-12-29 · ⏱️ Duração: 15 min

## Resumo em 3 linhas
A demo percorre a tela de criação de uma instância Oracle Linux, campo por campo, e no fim acessa a VM por SSH. Mais do que o passo a passo, ela mostra as opções que costumam cair em prova: os tipos de capacidade, as origens das imagens, os shapes, a versão do serviço de metadados (IMDS), o script de inicialização (cloud-init), as opções de segurança e de criptografia.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Básico:** Compute → Instances → Create instance
- Nome: pode ser mudado depois. Para a OCI, o que identifica o recurso é o OCID
- Compartment e availability domain (só aparecem os ADs da região)

**2. Tipos de capacidade (advanced options)**

| Tipo | O que é |
|---|---|
| On demand (padrão) | Num host compartilhado, com os recursos alocados por ordem de chegada |
| Preemptible | Usa a capacidade que está sobrando, com custo menor. Se a OCI precisar dela, a instância é recuperada e apagada |
| Capacity reservation | A instância usa recursos de uma reserva criada antes |
| Dedicated host | A instância fica num host que não é compartilhado com outros clientes |

- Para alguns shapes (GPU e HPC), dá para colocar a instância num compute cluster, pela opção cluster placement group

**3. Imagem**
- Platform images (publicadas pela Oracle): Oracle Linux, Ubuntu, CentOS, Windows
- Imagens de terceiros, como o AlmaLinux (publicado pela AlmaLinux Foundation)
- Marketplace: imagens de parceiros, como o firewall virtual da Cisco (ASA)
- Community: imagens criadas por outras tenancies da OCI

**4. Shape**
- Bare metal: depende do que existe na região. Tem opções avançadas de BIOS
- VM, organizadas por processador: AMD (E6, E5, E4...), Intel e Ampere (A1, e em algumas regiões A2), além de gerações antigas, GPU e HPC
- Ao aumentar as OCPUs, a banda de rede e o número máximo de VNICs aumentam junto (aula 13.5)

**5. Opções avançadas da imagem e do shape**

| Opção | O que faz |
|---|---|
| IMDS v1 → v2 | O Instance Metadata Service (o serviço de "dados sobre a própria instância"). A v2 exige um cabeçalho de autorização, o que aumenta a segurança |
| Initialization script (cloud-init) | Um script que a instância executa ao ligar pela primeira vez |
| Availability configuration | O que fazer numa manutenção: deixar a Oracle decidir, tentar a live migration (e reiniciar se falhar) ou receber um aviso para reiniciar antes, por conta própria |
| Oracle Cloud Agent | Quais plugins de agente ficam ativos na instância |

**6. Segurança**
- Shielded instance: protege o boot, com Secure Boot
- Confidential computing: criptografa os dados enquanto estão em uso, se o processador suportar
- Tags para o ZPR (Zero Trust Packet Routing)

**7. Rede**
- Nome da VNIC, VCN e subnet (a demo usou uma pública)
- IP privado (automático ou escolhido) e a opção de IP público (só numa subnet pública)
- IPv6, se a VCN suportar
- NSGs
- Hostname e registro DNS privado (o nome automático é hostname.subnet.vcn.oraclevcn.com, aula 10.8)
- Launch options, ou seja, o driver da VNIC: paravirtualizado, hardware-assisted ou deixar a Oracle escolher

**8. Chaves SSH:** gerar um par, enviar um arquivo, colar a chave pública ou não usar SSH. A demo colou o conteúdo do arquivo .pub.

**9. Armazenamento**
- Boot volume: tamanho e desempenho personalizáveis, e ele pode ser mantido quando a instância é apagada
- Criptografia em trânsito: ativada por padrão nas platform images
- Criptografia dos volumes: por padrão, com chaves gerenciadas pela Oracle. Dá para trocar por uma chave gerenciada por você
- Dá para anexar block volumes extras já na criação

**10. Revisar → Create → acessar**

    ssh -i ~/.ssh/chave-privada opc@IP-publico

- A chave pública vai na criação. A privada é usada para acessar
- No primeiro acesso, é preciso aceitar a fingerprint  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Dois itens desta tela valem muito para a trilha DevOps:
- cloud-init: é a forma de automatizar a configuração da VM no momento em que ela nasce (instalar o Docker, criar usuários, baixar o seu código). É o primeiro passo para infraestrutura como código, antes do Terraform.
- IMDS v2: vale conferir se as suas VMs estão com a v1. A v2 protege contra um tipo de ataque em que um invasor tenta enganar a aplicação para que ela leia as credenciais da instância no serviço de metadados. É um bom item de Blue Team para o lab.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O nome da instância pode mudar. O que identifica o recurso é o OCID.
- Capacidade: on demand (padrão), preemptible (mais barata, pode ser recuperada e apagada), capacity reservation e dedicated host.
- Imagens: platform, de terceiros, Marketplace (parceiros) e Community (outras tenancies).
- Mais OCPUs = mais banda de rede e mais VNICs.
- IMDS v2 = exige um cabeçalho de autorização, e é mais seguro.
- cloud-init = script executado na primeira inicialização.
- O boot volume pode ser preservado ao apagar a instância.
- Criptografia dos volumes: por padrão com chave da Oracle, e pode ser com chave sua.
- Usuário padrão do Oracle Linux: opc.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que identifica uma instância para a OCI: o nome ou o OCID?
2. Compare os 4 tipos de capacidade. O que acontece com uma instância preemptible quando a OCI precisa da capacidade?
3. Qual é a diferença entre as imagens do Marketplace e as da Community?
4. O que muda do IMDS v1 para o v2?
5. Para que serve o script de inicialização (cloud-init)?
6. Por padrão, com que tipo de chave os volumes são criptografados? Dá para mudar?
## Referências
- Documentação oficial da OCI: link da página relacionada
