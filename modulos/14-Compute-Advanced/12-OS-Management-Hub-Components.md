# Módulo 14 · Aula 12 — OS Management Hub — Componentes

> 📅 Data: 23026-12-29 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A aula apresenta as peças do OS Management Hub (management station, profiles, software sources, agentes, configuração de rede, Ksplice e relatórios) e o que é preciso configurar no IAM antes de usá-lo. Do lado do IAM, um grupo de usuários administra o serviço e um dynamic group reúne as instâncias gerenciadas, cada um com as suas policies. Detalhe de prova: dentro da OCI, o serviço suporta Oracle Linux e algumas versões do Windows Server. Fora da OCI, só Oracle Linux 7, 8 e 9.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **Componentes**

| Componente | Papel |
|---|---|
| Management station | Fica no datacenter ou na outra nuvem. Espelha e distribui os pacotes e é a ponte com o OSMH |
| Profiles | "Plantas" com as configurações que as instâncias precisam ter, para um gerenciamento consistente |
| Software sources | Os repositórios que as instâncias podem acessar, para padronizar o software |
| Agents | Instalados em cada instância gerenciada, fazem a comunicação com o hub |
| Network configuration | Conectividade e firewall para a station falar com o OSMH e com as instâncias |
| Ksplice | Aplica patches de segurança no kernel Linux sem reboot |
| Reports | Status das atualizações, vulnerabilidades de segurança e saúde dos sistemas |

**IAM: as três partes**
1. User group: quem administra o serviço (por exemplo, "OSMH-admins"). Dá para criar outros grupos com permissões mais restritas
2. Dynamic group: quais instâncias são gerenciadas, definidas por regras (os compartments ou subcompartments onde elas ficam)
   - Cresce e diminui sozinho conforme as instâncias são criadas ou removidas
   - Para instâncias fora da OCI, a regra inclui o recurso management agent do compartment
3. Policy statements: as permissões de cada um

**As policies (na forma, algo como):**

    Allow dynamic-group <grupo-instancias> to {OSMH_MANAGED_INSTANCE_ACCESS} in tenancy
    Allow group <OSMH-admins> to manage osmh-family in tenancy
    Allow group <OSMH-admins> to manage management-agents in tenancy
    Allow group <OSMH-admins> to manage management-agent-install-keys in tenancy

- 1ª: deixa os agentes das instâncias falarem com o serviço
- 2ª: deixa o grupo administrar todos os recursos do OSMH
- 3ª e 4ª: para a management station (agentes e chaves de instalação dos agentes)
- Dá para limitar as permissões a um compartment. Nesse caso, a leitura de profiles e software sources precisa continuar no nível da tenancy (para replicar os software sources e usar os profiles fornecidos pelo serviço)

**Sistemas suportados**

| Onde | Sistemas |
|---|---|
| Dentro da OCI | Oracle Linux e versões específicas do Windows Server |
| On-premises e outras nuvens | Oracle Linux 7, 8 e 9 |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O dynamic group já está na sua lista de pendências: o backup com SGW + dynamic group. É o mesmo mecanismo daqui: em vez de dar permissão a uma pessoa, você dá permissão a "todas as instâncias deste compartment", e as VMs se autenticam sozinhas na OCI, sem chave de API guardada no servidor (o que se chama instance principal).

Uma regra de dynamic group costuma ter esta cara:

    ALL {instance.compartment.id = '<OCID do compartment>'}

(e como tem OCID, não vai para o repositório público 😉)
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Profile = configuração padrão das instâncias. Software source = repositórios permitidos.
- Management station = ponte e espelho de pacotes para fora da OCI.
- Ksplice = patch de kernel sem reboot.
- O dynamic group é que dá permissão às instâncias (agentes). O user group dá permissão às pessoas.
- O dynamic group é definido por regras de compartment e se atualiza sozinho.
- Policies em compartment: a leitura de profiles e software sources continua na tenancy.
- Fora da OCI, só Oracle Linux 7, 8 e 9. Dentro da OCI, também versões do Windows Server.
- O Ubuntu do seu lab não está na lista.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre um profile e um software source?
2. O que é a management station e onde ela fica?
3. Para que servem o user group e o dynamic group no IAM do OS Management Hub?
4. Como o dynamic group sabe quais instâncias incluir?
5. Se você limitar as policies a um compartment, que permissão precisa continuar no nível da tenancy?
6. Quais sistemas o OSMH suporta dentro da OCI? E fora dela?
## Referências
- Documentação oficial da OCI: link da página relacionada
