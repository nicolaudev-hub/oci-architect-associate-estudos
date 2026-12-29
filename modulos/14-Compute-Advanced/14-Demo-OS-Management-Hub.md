# Módulo 14 · Aula 14 — Demo: OS Management Hub para instâncias OCI

> 📅 Data: 2026-12-29 · ⏱️ Duração: 11 min

## Resumo em 3 linhas
A demo configura o OS Management Hub do zero e mostra o ciclo completo. O Policy Advisor cria sozinho os grupos, o dynamic group e as policies. Depois vêm os software sources (vendor e custom com filtros) e um profile. Por fim, as instâncias são registradas (uma nova e uma existente) e as atualizações são automatizadas com relatórios e jobs agendados.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Habilitar o serviço:** Observability & Management → OS Management Hub → Overview
- Escolher o compartment (a demo usou o root) → Enable OS Management Hub
- O Policy Advisor confere as policies existentes e mostra o que vai criar:
  - grupos de usuários: OSMH admins e OSMH operators
  - dynamic group: OSMH instances
  - policies: OSMH policies
- ⚠️ O dynamic group só inclui as instâncias do compartment escolhido. Para subcompartments, rode o Advisor de novo em cada um
- Setup → Setup → conferir em Identity → Default domain → grupos e dynamic group

**2. Software sources**
- Vendor: escolher o fabricante, a versão do SO e a arquitetura → marcar os repositórios → Add
- Custom: Create custom source → nome (Linux 8 Custom Source)
  - Opção: receber as atualizações automáticas do vendor, ou travar com um número de versão (o versioned custom, útil para os lifecycle environments)
  - Escolher o vendor source de base → filtros: incluir ou excluir pacotes e módulos (a demo incluiu os grupos de servidores de rede e de ferramentas de segurança, e excluiu um pacote) → os filtros podem ser editados depois

**3. Profile:** Create profile
- Tipo: instâncias da OCI ou on-premises/outras nuvens (este exige os dados da management station)
- Para a OCI: vendor, versão e arquitetura
- Opção default profile: instâncias com a mesma configuração que não escolherem um profile usam este automaticamente
- Software sources + grupo + lifecycle stage → Create

**4. Registrar uma instância nova**
- Create instance → Oracle Linux 8 → rede e chave SSH
- Advanced → Oracle Cloud Agent → ativar o plugin OS Management Hub → escolher o profile → Create
- Na instância: plugin running → seção OS Management → "scanning for updates" = registrada ✅

**5. Registrar uma instância existente**
- SSH na instância → conferir a versão do Oracle Cloud Agent: precisa ser 1.40.0 ou maior → atualizar se necessário
- Instância → Oracle Cloud Agent → ativar o plugin do OSMH → esperar o status running

**6. Operar**

| Onde | O que faz |
|---|---|
| Instances | Lista as instâncias registradas e o status (registered / active) |
| Reports | Atualizações pendentes de cada instância |
| Jobs → Create job | Compartment + agenda → o serviço verifica as instâncias, confere os software sources e aplica as atualizações no horário |
| Instância → Resources → Jobs | Histórico das atualizações aplicadas naquela instância (Completed jobs) |  

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O ciclo da demo (padronizar o que pode ser instalado → aplicar às máquinas → agendar → conferir o histórico) é o mesmo de qualquer gestão de patches, inclusive do que você faz no Intune: políticas, anéis de atualização e relatórios de compliance.

No seu lab, o OSMH não serve para as VMs Ubuntu (ele não suporta Ubuntu). Para testar, seria preciso criar uma VM Always Free com Oracle Linux. Antes, confira na página de preços da OCI se o serviço tem custo para instâncias da OCI.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O OSMH é habilitado por compartment.
- O Policy Advisor cria os grupos, o dynamic group e as policies automaticamente.
- O dynamic group criado pelo Advisor só cobre o compartment escolhido, sem os subcompartments.
- Custom software source: filtros para incluir ou excluir pacotes e módulos. Pode seguir o vendor automaticamente ou ficar travado numa versão.
- Default profile = usado automaticamente pelas instâncias compatíveis que não têm profile.
- Profile on-premises exige a management station.
- Instância existente: Oracle Cloud Agent 1.40.0 ou maior + ativar o plugin.
- Jobs = atualizações agendadas e automáticas.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que o Policy Advisor cria ao habilitar o OS Management Hub?
2. Por que é preciso rodar o Advisor de novo para cada subcompartment?
3. Na criação de um custom software source, qual é a diferença entre seguir o vendor automaticamente e travar com uma versão?
4. O que é um default profile?
5. O que é preciso para registrar uma instância que já existe?
6. Como automatizar as atualizações e conferir o histórico de uma instância?
## Referências
- Documentação oficial da OCI: link da página relacionada
