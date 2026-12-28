# Módulo 10 · Aula 03 — Componentes do serviço de DNS

> 📅 Data: 2026-12-28 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
A aula apresenta as peças que formam o DNS de um domínio: o domínio em si, a zona onde ficam os registros, os labels (que formam os subdomínios), as child zones (subdomínios independentes, delegados a outros servidores) e os resource records, que guardam a informação de fato (como o IP de um nome).

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| | Componente | O que é | Exemplo |
|---|---|---|
| Domínio | Uma parte da árvore do DNS cujo controle foi delegado a alguém | oracle.com |
| Zona | Uma parte do namespace do DNS. Toda zona nasce com os registros SOA e NS | a zona de oracle.com |
| Label | O pedaço adicionado na frente do nome da zona, separado por ponto, que forma um subdomínio | www em www.oracle.com |
| Child zone | Um subdomínio independente, com os seus próprios registros SOA e NS | uma zona separada para dev.oracle.com |
| Resource records | Os registros com a informação específica da zona | A, AAAA, MX... |

**A estrutura dos nomes**

    www . oracle . com .
     │      │       │   └── raiz
     │      │       └── TLD
     │      └── domínio
     └── label

**Child zone e delegação**
- A child zone tem os seus próprios SOA e NS, ou seja, pode ser administrada por outros servidores
- Mas a zona-mãe precisa ter um registro NS apontando para os servidores da child zone. É esse NS que "encaminha" as consultas para a zona filha. Isso é a delegação de DNS, que a visão geral do módulo citou.

**Resource records citados na aula**

| Registro | Guarda |
|---|---|
| A | O endereço IPv4 de um nome |
| AAAA | O endereço IPv6 de um nome |
| MX | O servidor de e-mail do domínio |

(Outros comuns no dia a dia, fora da aula: CNAME, um apelido que aponta para outro nome, e TXT, texto livre, muito usado para verificar a posse do domínio.)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Quando você colocar o GPS no ar, o que vai fazer é exatamente isto: criar um registro A com o label do subdomínio (por exemplo, gps.seudominio.com.br) apontando para o IP reservado da A1. Se usar o DuckDNS, ele faz isso por você: o seunome.duckdns.org vira um registro A gerenciado pelo DuckDNS.

E uma dica para entender na prática:

    dig oracle.com A
    dig oracle.com MX
    dig oracle.com NS

Cada comando pede um tipo de registro diferente do mesmo domínio.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Toda zona tem os registros SOA e NS.
- O label é o que vem antes do nome da zona (www).
- A child zone é independente, com SOA e NS próprios.
- Para a child zone funcionar, a zona-mãe precisa de um NS apontando para ela (a delegação).
- A = IPv4. AAAA = IPv6. MX = servidor de e-mail.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais registros toda zona de DNS tem ao ser criada?
2. Em www.oracle.com, qual parte é o label?
3. O que é uma child zone? O que a zona-mãe precisa ter para ela funcionar?
4. Qual é a diferença entre os registros A, AAAA e MX?
5. Que registro você criaria para fazer gps.seudominio.com.br apontar para o IP da sua A1?
## Referências
- Documentação oficial da OCI: link da página relacionada
