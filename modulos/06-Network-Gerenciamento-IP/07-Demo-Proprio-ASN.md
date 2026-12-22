# Módulo 06 · Aula 7 — Demo Proprio ASN

> 📅 Data: 2026-12-22 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Além de trazer os seus IPs (BYOIP), uma empresa pode trazer o seu ASN, o número que identifica a rede dela na internet. Assim, os IPs dela passam a ser anunciados pela OCI usando o próprio ASN da empresa. O processo é quase igual ao do BYOIP: token → RIR → finalizar a importação.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Primeiro, o básico: o que é ASN e BGP?

BGP (Border Gateway Protocol) é o protocolo que as grandes redes usam para anunciar umas às outras quais IPs elas alcançam. É o "GPS" da internet.
ASN (Autonomous System Number) é o número de identificação de cada uma dessas redes no BGP. Cada provedor, nuvem ou empresa grande tem o seu.

Os ASNs da Oracle

Onde	ASN
Todas as regiões comerciais	31898
Exceção: Jovanovac (Sérvia)	14544

Características do BYOASN

Pode ser usado em qualquer região comercial da OCI, não só na home region
Caminho no console: Networking → IP Management → BYOASN → Import
Campos: nome e o número do ASN

O fluxo (igual ao do BYOIP)

1. Importar o ASN no console
2. Pegar o TOKEN de validação
3. Colocar o token no banco de dados do seu RIR
4. Voltar ao console → "Finish import"
5. Criar uma ROA no RIR com o SEU ASN + o ASN da Oracle (31898)
   → a OCI passa a anunciar o seu prefixo de IP através do seu ASN

RIRs suportados (3 dos 5 do mundo)

RIR	Região
ARIN	América do Norte
APNIC	Ásia-Pacífico
RIPE NCC	Europa (e Oriente Médio)

Isso responde à dúvida da aula 6.5: o LACNIC, o RIR da América Latina, não está na lista mostrada na demo. Uma empresa brasileira com IPs registrados no LACNIC não conseguiria usar BYOIP nem BYOASN, pelo menos na versão do curso. Como isso pode mudar, confira a documentação antes de afirmar num projeto real.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab e com o mercado

Assim como o BYOIP, o BYOASN é coisa de empresa grande ou provedor, sem aplicação no seu lab. Mas BGP e ASN são conceitos que aparecem bastante em entrevistas de Cloud e redes, especialmente quando o assunto é conexão híbrida (FastConnect e VPN, que vêm nas próximas aulas). Se perguntarem "como a internet sabe chegar até os IPs da sua empresa?", a resposta é: pelo BGP, que anuncia os prefixos associados ao ASN da empresa.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
ASN comercial da Oracle: 31898. Esse número costuma cair, inclusive na parte de FastConnect.
BYOASN não fica preso à home region, funciona em qualquer região comercial.
Processo = token no RIR + finalizar a importação, a mesma lógica do BYOIP.
A ROA, nesse caso, leva os dois ASNs: o seu e o da Oracle (31898).
RIRs suportados: ARIN, APNIC e RIPE NCC.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
O que é um ASN? E o BGP?
Qual é o ASN comercial da Oracle?
O BYOASN só pode ser usado na home region?
Quais RIRs a OCI suporta para BYOASN, segundo a demo?
Que ASNs entram na ROA para a OCI anunciar os seus IPs pelo seu ASN?
## Referências
- Documentação oficial da OCI: link da página relacionada