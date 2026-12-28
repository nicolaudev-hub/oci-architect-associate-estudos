# Módulo 10 · Aula 04 — Zonas

> 📅 Data: 2026-12-28 · ⏱️ Duração: 2 min

## Resumo em 3 linhas
Uma zona de DNS é a parte do namespace administrada por uma organização ou um administrador específico. É ali que ficam os registros "oficiais" (A, AAAA, MX, CNAME...), guardados nos servidores de nomes da OCI. Na OCI existem dois tipos de zona: a pública, que responde para a internet, e a privada, que resolve nomes de endereços privados dentro da VCN.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que é uma zona**
- A parte do namespace do DNS gerenciada por uma organização ou administrador
- Um espaço administrativo que dá controle granular sobre os componentes do DNS, como os servidores de nomes autoritativos
- Guarda os registros confiáveis do domínio (A, AAAA, MX, CNAME...), nos servidores de nomes da OCI

**Registros criados automaticamente:** ao criar uma zona, a OCI cria sozinha o registro NS (name server) e o SOA (start of authority).

**Os dois tipos de zona na OCI**

| Tipo | Para quê |
|---|---|
| Pública | Guarda os registros do domínio nos servidores de nomes da OCI, que respondem às consultas vindas da internet |
| Privada | Resolve nomes para endereços privados, dentro da VCN |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Pensando nas suas VMs: uma zona privada permitiria dar nomes internos a elas (por exemplo, osrm.lab.interno apontando para o IP privado da A1), usados só dentro da VCN. É parecido com o que o MagicDNS do Tailscale já faz por você (vnic-davizao.tail1d1878.ts.net), mas nativo da OCI e restrito à VCN.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Zona = a parte do namespace sob uma administração.
- NS e SOA são criados automaticamente com a zona.
- Zona pública → responde para a internet.
- Zona privada → resolve endereços privados dentro da VCN.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é uma zona de DNS?
2. Quais registros são criados automaticamente com uma zona?
3. Qual é a diferença entre uma zona pública e uma privada na OCI?
4. Onde ficam guardados os registros de uma zona pública da OCI?
## Referências
- Documentação oficial da OCI: link da página relacionada
