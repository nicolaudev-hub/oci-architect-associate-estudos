# Módulo 10 · Aula 02 — O que é DNS?

> 📅 Data: 2026-12-28 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
O DNS (Domain Name System) traduz nomes fáceis de lembrar (www.oracle.com) em endereços IP, que é o que os computadores realmente entendem. É como a agenda do celular: você procura pelo nome, e o telefone disca o número. A aula mostra o caminho de uma consulta DNS, a diferença entre servidor recursivo e autoritativo, e os recursos do DNS público da OCI.


## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O caminho de uma consulta: www.example.com**

    Navegador ──► servidor DNS recursivo
                   ├─1─► servidores raiz (.)            → "pergunte aos servidores do .com"
                   ├─2─► servidores TLD (.com)          → "pergunte aos servidores do example.com"
                   └─3─► servidor autoritativo (example.com) → "o IP é X.X.X.X"
    Navegador ◄── recebe o IP e abre o site

- TLD (Top Level Domain) = o domínio de topo, como .com, .br, .org

**Recursivo × autoritativo**

| Tipo | Papel |
|---|---|
| Recursivo (não autoritativo) | Não tem os registros. Sai perguntando (raiz → TLD → autoritativo) até achar a resposta e devolve para o cliente |
| Autoritativo | Tem os registros do domínio e dá a resposta "oficial" |

**O que o DNS da OCI faz**
- Criar e gerenciar zonas de DNS dos domínios da sua empresa (na aula, uma zona pública do tipo primary)
- Toda zona nasce com dois registros: NS (name server) e SOA (start of authority)
- Adicionar registros à zona e deixar a rede de borda (edge) da OCI responder às consultas do seu domínio
- Importar arquivos de zona no formato BIND, o padrão da indústria

**Benefícios do DNS público da OCI**
- Latência de consulta baixa e consistente, com respostas via anycast a partir das regiões comerciais da OCI
- Proteção contra DDoS embutida
- Alta resiliência contra falhas e ataques
- Propagação rápida das mudanças de DNS
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Dá para ver todo esse caminho acontecendo no seu Debian (ou numa VM):

    dig +trace oracle.com

O +trace mostra cada salto da consulta: primeiro os servidores raiz, depois os do .com e, por fim, os servidores autoritativos da Oracle. É exatamente o diagrama da aula, ao vivo.

Também vale testar com o seu próprio nome do Tailscale (dig vnic-davizao.tail1d1878.ts.net), para ver como ele é resolvido.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- DNS = nome → IP.
- Ordem da resolução: recursivo → raiz → TLD → autoritativo.
- O recursivo pergunta. O autoritativo tem os registros e responde.
- Toda zona nasce com os registros NS e SOA.
- A OCI importa zonas no formato BIND.
- Benefícios: anycast (baixa latência), proteção contra DDoS embutida, resiliência e propagação rápida.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a função principal do DNS?
2. Descreva o caminho de uma consulta DNS para www.example.com, salto por salto.
3. Qual é a diferença entre um servidor DNS recursivo e um autoritativo?
4. Quais registros toda zona de DNS da OCI tem ao ser criada?
5. Cite dois benefícios do DNS público da OCI.
## Referências
- Documentação oficial da OCI: link da página relacionada
