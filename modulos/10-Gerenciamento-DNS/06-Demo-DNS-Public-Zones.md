# Módulo 10 · Aula 06 — Demo: zonas DNS públicas

> 📅 Data: 2026-12-28 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo faz os 3 passos da zona pública com um domínio de verdade (ocicertified.net, comprado no whois.com): cria a zona na OCI, troca os servidores de nomes no registrador e adiciona os registros apontando para o IP do Load Balancer da demo 9.8. No fim, o domínio abre o site alternando entre VM1 e VM3. Também aparece uma diferença importante entre os registros A, CNAME e ALIAS.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O ponto de partida**
- Domínio ocicertified.net comprado no whois.com (o registrador)
- Os servidores de nomes ainda são os do registrador, então o domínio abre uma página padrão dele (uma "lander page")
- Objetivo: fazer o domínio apontar para o IP público do Load Balancer

**1. Criar a zona pública**
- Networking → DNS Management → Public Zones → escolher o compartment → Create Zone
- Método: manual (também dá para importar um arquivo de zona, útil quando há muitos registros)
- Tipo: Primary (também existe Secondary) → nome: ocicertified.net (igual ao domínio)
- A OCI gera 4 servidores de nomes

**2. Delegar (no painel do whois.com)**
- O registrador exige pelo menos 2 servidores de nomes. A OCI deu 4, e todos foram cadastrados
- Resultado imediato: o domínio para de abrir a página do registrador e passa a dar erro. Isso é esperado: quem responde agora é a OCI, e ainda não existe nenhum registro A

**3. Adicionar o registro A (o domínio "puro")**
- Add Record → nome vazio = o domínio "nu" (naked/apex domain), ocicertified.net
- Tipo: A (IPv4) → TTL: o padrão → RDATA: o IP do Load Balancer
- Save → Review → Publish. Só salvar não basta: a mudança só vale depois de publicada
- Depois de um tempo, ocicertified.net abre o site, alternando VM1 e VM3 ✅

**4. Adicionar o www**
- www.ocicertified.net não funciona, porque é outro nome e precisa do seu próprio registro
- Duas opções:

| Registro | O que é |
|---|---|
| CNAME (canonical name) | Padrão do DNS: um nome que aponta para outro nome |
| ALIAS | Registro proprietário da Oracle ("Oracle ALIAS") |

- Escolhido: CNAME, com o nome www apontando para ocicertified.net
- Save → Review → Publish → www.ocicertified.net funciona ✅
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Por que existe o ALIAS, se o CNAME já faz "nome → nome"? Pela regra do DNS, o domínio "nu" (ocicertified.net, sem www) não pode ser um CNAME, porque ele já precisa ter os registros NS e SOA. Por isso os provedores criaram registros próprios como o ALIAS, que funcionam como um CNAME, mas são permitidos na raiz do domínio. Na demo, o domínio "nu" usou um registro A com o IP, e o www usou CNAME apontando para ele, que é a combinação mais comum.

Para o GPS, a mesma lógica: um registro A com o IP reservado da A1 para o domínio, e um CNAME para o www, se você quiser que os dois funcionem.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Caminho no console: Networking → DNS Management → Public Zones.
- Zona: criação manual ou por importação. Tipo primary ou secondary.
- A OCI gera 4 servidores de nomes, e o registrador costuma exigir no mínimo 2.
- Depois de delegar e antes de criar os registros, o domínio não resolve para nada.
- Save não basta: é preciso Review + Publish.
- O domínio "nu" (apex) e o www são nomes diferentes, e cada um precisa do seu registro.
- CNAME = padrão (nome → nome). ALIAS = proprietário da Oracle.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que o domínio parou de abrir a página do registrador logo depois da troca dos servidores de nomes?
2. Quantos servidores de nomes a OCI gerou, e quantos o registrador exigia?
3. Depois de salvar um registro, o que mais é preciso fazer para ele valer?
4. Por que www.ocicertified.net não funcionava depois de criar o registro A do domínio?
5. Qual é a diferença entre os registros CNAME e ALIAS?
## Referências
- Documentação oficial da OCI: link da página relacionada
