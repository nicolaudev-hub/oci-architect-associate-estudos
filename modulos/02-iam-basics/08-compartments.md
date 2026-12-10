# Módulo 02 · Aula 8 — Compartments

> 📅 Data: 2026-12-09 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
Compartments são contêineres lógicos que organizam os recursos da OCI, como pastas no computador. Servem para duas coisas: organizar (agrupar o que é relacionado) e isolar o acesso (as policies podem ser limitadas a um compartment).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Tenancy = root compartment Ao criar a conta OCI, você recebe a tenancy, que é o compartment raiz: a "pasta principal". Dentro dela você cria outros compartments, como subpastas.

Tenancy (root compartment)
├── Rede        → VCN, Load Balancer
├── Storage     → Block Volume, File Storage
├── Producao
└── Desenvolvimento

Não é obrigatório criar compartments (dá para deixar tudo no root), mas a boa prática é criar compartments dedicados. A forma de organizar é livre: por tipo de recurso, projeto, equipe, ambiente...

2. As 6 características dos compartments

Característica	                        O que significa
Um recurso, um compartment	            Cada recurso pertence a exatamente um compartment. Uma VM não pode estar no A e no B ao mesmo tempo
Controle de acesso	                    As policies podem valer para a tenancy inteira ou só para um compartment
Recursos interagem entre compartments	A VCN pode ficar no compartment Rede e as VMs no Producao, e a VM se conecta à VCN normalmente
Recursos podem ser movidos	            Dá para mover uma VM do Compartment A para o B
Compartments são globais	            Valem para todas as regiões assinadas. Uma instância em Phoenix e outra em Lisboa podem estar no mesmo compartment
Aninhamento (nested)	                Até 6 níveis de profundidade (ex.: Projeto → Equipe → Ambiente)

3. Policy attachment (detalhado em aula futura) A policy é anexada a um compartment, e isso define quem pode ver, modificar ou excluir aquela policy. |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
onexão com o seu lab
Domínio separa quem (identidades); compartment separa o quê (recursos). Os dois se juntam na policy: Allow group <domínio>/<grupo> to ... in compartment <nome>.
Conferir em qual compartment estão as 3 VMs e a VCN_Davizao. O plano do Terraform pede um compartment Lab, para a policy do usuário do Terraform ficar limitada a ele.
Estrutura possível:
Tenancy (root)
├── Producao  → GPS (A1), OSRM
├── Infra     → monitoramento (e2-mon), VCN
└── Lab       → Terraform e testes
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Compartimentos são containeres logicos(virtuais) que armazenam recursos, elas funcionam como se fossem pastas de um computador e servem para agrupar oque é relacionado e isolar acesso( ja que as politicas podem ser agrupadas pro compartimentos)
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
🚨 ERREI NO SKILL CHECK: compartments podem ser aninhados em até SEIS (6) níveis de profundidade. Não são 2, nem ilimitados. Pense em 6 camadas de pastas dentro da tenancy.

Tenancy = root compartment. Sinônimos que aparecem na prova.
Um recurso pertence a um único compartment. Pegadinha: "pode estar em dois?" → não.
Recursos em compartments diferentes conversam entre si. O isolamento do compartment é de gestão e acesso, não de rede (quem isola rede são VCN, subnets, Security Lists e NSGs).
Compartments são globais, não regionais. Já os recursos (VM, VCN) são regionais ou de AD.
Recursos podem ser movidos entre compartments.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Qual é o outro nome da tenancy na OCI?
Uma VM pode estar em dois compartments ao mesmo tempo?
A VCN está no compartment Rede e a VM no Producao. A VM consegue usar a VCN? Por quê?
Você criou um compartment em São Paulo. Dá para colocar nele uma instância criada em Vinhedo?
Quantos níveis de compartments aninhados a OCI permite? (a que errei!)
Qual é a diferença entre o que um domínio separa e o que um compartment separa?
## Referências
- Documentação oficial da OCI: link da página relacionada