# Módulo 06 · Aula 5 — BYOIP (Bring Your Own IP)

> 📅 Data: 2026-12-22 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
Normalmente, todo IP público da OCI pertence à Oracle. Com o BYOIP, uma empresa traz para a OCI os IPs públicos que já possui, por exemplo do data center próprio. O motivo principal é migrar sem quebrar nada: aplicações e parceiros que dependem daqueles IPs continuam funcionando.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  Por que usar BYOIP

Continuidade da solução: IPs fixos no código, em dispositivos ou em regras de firewall de parceiros continuam valendo
Reputação do IP: alguns serviços confiam em faixas de IP conhecidas e contíguas. Trocar de IP pode afetar, por exemplo, a entrega de e-mails.
Organização: permite agrupar IPv4 em IP pools e usar esses pools em recursos como load balancers

RIR (Regional Internet Registry): é o órgão que registra quem é dono de cada faixa de IP. A Oracle valida a sua posse consultando o RIR.

Limites de tamanho

Tipo	Tamanho permitido
IPv4	De /24 (mínimo) a /8 (máximo)
IPv6	/48 ou maior

O fluxo, passo a passo

1. Você solicita a importação do bloco IPv4/prefixo IPv6
2. A Oracle emite um TOKEN DE VERIFICAÇÃO
3. Você adiciona o token ao registro do bloco no RIR     (~1 dia)
4. Você cria uma ROA no RIR, informando o ASN BGP da Oracle
5. Você pede que a Oracle finalize a importação
6. A Oracle consulta o RIR e valida a posse             (até 10 dias úteis)
7. A Oracle provisiona os IPs no seu compartment
8. Você ANUNCIA o bloco para a internet

ROA (Route Origin Authorization): uma autorização registrada no RIR dizendo que a Oracle pode anunciar o seu bloco de IPs na internet, usando o ASN BGP da Oracle. Sem a ROA, a Oracle não consegue anunciar os seus IPs.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com o lab e com o mercado

No seu lab, o BYOIP não se aplica: você não possui um bloco de IPs registrado, e o mínimo seria uma /24 inteira (256 IPs). Mas o conceito aparece muito em empresas grandes migrando para a nuvem. Numa entrevista, se alguém perguntar "como migrar sem trocar os IPs que os clientes já liberaram no firewall deles?", a resposta é BYOIP.

No Brasil, o RIR da região é o LACNIC, e o registro nacional é feito pelo Registro.br. Vale saber o nome, mas confira na documentação da Oracle quais RIRs são suportados antes de afirmar isso numa prova ou num projeto.

As siglas BGP e ASN vão voltar na próxima aula ("Demo Próprio ASN").
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Tamanhos: IPv4 de /24 a /8; IPv6 /48 ou maior. Questão de número, cai fácil.
Quem valida a posse? A Oracle, consultando o RIR.
ROA = autoriza a Oracle a anunciar o bloco, com o ASN BGP da Oracle.
Prazos: o token leva cerca de 1 dia; o processo todo, até 10 dias úteis.
IP Pools só para IPv4.
Caso de uso clássico: migração de aplicações com IPs fixos ("hardcoded") → BYOIP.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Por que uma empresa usaria BYOIP numa migração?
Qual é o tamanho mínimo e máximo de um bloco IPv4 no BYOIP? E o mínimo para IPv6?
O que é o RIR, e qual é o papel dele no processo?
O que é uma ROA, e o que acontece se você não criá-la?
Quanto tempo o processo completo pode levar?
## Referências
- Documentação oficial da OCI: link da página relacionada