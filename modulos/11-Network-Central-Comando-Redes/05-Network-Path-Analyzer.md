# Módulo 11 · Aula 05 — Network Path Analyzer

> 📅 Data: 2026-12-28 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O Network Path Analyzer (NPA) descobre problemas de conectividade sem mandar nenhum pacote: ele analisa automaticamente a configuração (route tables, security lists, NSGs, gateways) e diz se o tráfego de uma origem consegue chegar a um destino. Se não consegue, mostra salto por salto onde ele para e por quê. É gratuito, e funciona dentro da OCI, entre a OCI e o on-premises, e entre a OCI e a internet.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como funciona**
- Análise automática da configuração: regras de rota, regras de segurança e consultas aos componentes de rede
- Visualização do caminho salto por salto
- Análise bidirecional (ida e volta) ou unidirecional (só ida)

**Características**
- Aponta com precisão problemas de roteamento e de segurança
- Suporta conectividade com a Oracle Services Network, via Service Gateway ou private endpoint
- Não envia tráfego real: só examina a configuração
- Gratuito, não importa quantas análises você rode
- Cenários suportados:

| Origem | Destino |
|---|---|
| OCI | OCI |
| OCI | On-premises |
| OCI | Internet |

**Os dois exemplos da aula**

| Cenário | Problema encontrado | Resultado |
|---|---|---|
| Duas VCNs ligadas a um DRG | A security list está mal configurada e bloqueia o tráfego que vem do DRG | Unreachable |
| VM da OCI → DNS público do Google | Não há rota configurada + uma regra de egress bloqueia o acesso | Unreachable (basta criar a rota e ajustar a regra) |

**Casos de uso**

| Caso de uso | Benefício |
|---|---|
| Troubleshooting de rota e segurança | Reduz bastante o tempo médio de resolução (MTTR) de falhas de conectividade |
| Validação antes de ir para produção | Confirma que a rede vai funcionar como planejado antes de colocar a aplicação no ar, evitando atrasos |
| Verificação proativa | Valida as políticas de roteamento e segurança antes que alguém reclame |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O NPA é gratuito e não gera tráfego, então é uma ferramenta perfeita para testar no seu lab sem custo. Um uso ideal: antes de expor o GPS com o Caddy na A1, rode uma análise da internet até a porta 443 da A1. Ele vai conferir a route table, o Internet Gateway, a security list e o NSG de uma vez só, e apontar o que estiver faltando.

Só não esqueça do limite que vimos na aula 11.2: o NPA não enxerga o firewall dentro da VM (o iptables). Se ele disser "reachable" e o site ainda não abrir, o próximo suspeito é o firewall do sistema operacional, ou o próprio serviço parado.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O NPA analisa a configuração, não envia tráfego real.
- Analisa rotas e regras de segurança (security lists e NSGs).
- Mostra o caminho salto por salto, e pode ser bidirecional ou unidirecional.
- É gratuito.
- Cenários: OCI ↔ OCI, OCI ↔ on-premises e OCI ↔ internet.
- Suporta a OSN via Service Gateway ou private endpoint.
- Casos de uso: troubleshooting (menor MTTR) e validação antes da produção.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Como o Network Path Analyzer descobre problemas de conectividade? Ele envia pacotes reais?
2. Qual é a diferença entre a análise bidirecional e a unidirecional?
3. Quais cenários de origem e destino o NPA suporta?
4. Quanto custa usar o NPA?
5. Cite dois casos de uso do NPA.
## Referências
- Documentação oficial da OCI: link da página relacionada
