# Módulo 20 · Aula 02 — Visão geral do File Storage

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O File Storage é um sistema de arquivos de rede (NFS v3) totalmente gerenciado e elástico: cresce sozinho, de um byte até 8 exabytes, sem você reservar espaço antes. Qualquer instância da VCN (bare metal, VM ou contêiner) pode montá-lo, e também redes de fora da VCN, via peering, FastConnect ou VPN IPsec. Os dados são replicados dentro do AD, criptografados por padrão (AES-256) e podem ser protegidos com snapshots e criptografia em trânsito (TLS).

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  
**Características**

| Característica | Detalhe |
|---|---|
| Protocolo | NFS versão 3.0 |
| Bloqueio de arquivos | NLM (Network Lock Manager) |
| Durabilidade | Dados replicados dentro de cada AD |
| Gerenciamento | Totalmente gerenciado e elástico |
| Escala | Cresce automaticamente até 8 exabytes, sem provisionar espaço antes |
| Proteção | Snapshots |
| Criptografia em repouso | Sempre, com AES-256. Por padrão com chaves da Oracle, ou com chaves do cliente no Vault |
| Criptografia em trânsito | Opcional, com TLS |

**Quem pode acessar**
- Qualquer instância bare metal, VM ou contêiner na VCN
- De fora da VCN: VCN peering, FastConnect ou VPN IPsec (lembra do módulo 7?)

**Casos de uso**
- Lift and shift de aplicações corporativas que precisam de NFS (ex.: Oracle E-Business Suite)
- Crescimento de dados estruturados e não estruturados
- Análise de dados (analytics) com armazenamento compartilhado
- Aplicações scale-out
- Ambientes de teste e desenvolvimento
- Armazenamento persistente para contêineres
- Grandes clusters de milhares de instâncias com armazenamento compartilhado de alto desempenho
 |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O caso de uso "armazenamento persistente para contêineres" é exatamente o problema que a migração do GPS para o Docker vai trazer: contêineres são descartáveis, e os dados (banco, tiles) precisam ficar fora deles. Numa VM só, um volume local resolve. Mas, se um dia você tiver várias VMs ou um cluster Kubernetes, um File Storage montado em todas é a forma mais simples de compartilhar os dados.

Uma observação sobre custo: pelo que eu sei, o File Storage não faz parte do Always Free. Confira antes de criar qualquer file system no lab, porque ele cobra pelo espaço usado.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- File Storage = NFS v3, com bloqueio de arquivos pelo NLM.
- Escala automática até 8 EB, sem provisionamento prévio.
- Dados replicados dentro do AD.
- Acesso pela VCN, ou de fora dela por peering, FastConnect ou VPN IPsec.
- Criptografia em repouso AES-256 por padrão (chave da Oracle ou do cliente).
- Criptografia em trânsito opcional, com TLS.
- Snapshots para proteger os dados.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que protocolo e versão o File Storage usa? E qual protocolo cuida do bloqueio de arquivos?
2. Até que tamanho um file system pode crescer, e é preciso reservar espaço antes?
3. Como os dados do File Storage são protegidos em termos de durabilidade?
4. Como acessar um file system a partir de uma rede fora da VCN?
5. Como os dados são criptografados em repouso e em trânsito?
6. Cite três casos de uso do File Storage.
## Referências
- Documentação oficial da OCI: link da página relacionada
