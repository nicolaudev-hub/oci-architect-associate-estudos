# Módulo 17 · Aula 19 — Demo: Private Endpoints

> 📅 Data: 2026-12-30 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
O service gateway já deixa uma VM numa subnet privada acessar o Object Storage sem passar pela internet, mas o tráfego vai para os endpoints públicos do serviço. Quando o compliance exige mais, existe o private endpoint: um IP privado dentro da sua própria subnet, com um nome DNS próprio, por onde as requisições chegam ao Object Storage sem sair da rede interna. Ele ainda permite limitar o acesso a buckets específicos (access targets) e filtrar com NSGs.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Cenário:** a instância private01 (10.0.1.121), numa subnet privada, já acessa o Object Storage pelo service gateway, autenticando-se como instance principal:

    export OCI_CLI_AUTH=instance_principal
    oci os ns get
    oci os object put -bn demo-aa-ocicli --file <arquivo>

- Exportar a variável evita passar a opção de autenticação em todo comando

**1. Criar o private endpoint:** Storage → Private endpoints → Create
- Nome: demo → DNS prefix: demo (entra no nome DNS completo)
- VCN compartment → VCN demovcn01 → subnet privada (o endpoint fica no mesmo compartment da VCN)
- Access target: namespace (um por tenancy) + OCID do compartment + bucket (padrão: qualquer bucket do compartment, com curinga)
- Advanced options:
  - IP privado da subnet (ou automático)
  - NSG: ⚠️ só pode ser escolhido na criação, não depois
  - DNS prefixes adicionais (nomes secundários)
- Create → work request até 100% → status Active

**2. Os nomes do endpoint:** View details → Fully qualified domains
- Versões: a nativa, a Swift e a compatível com S3
- O nome tem o prefixo (demo-) + o namespace + a palavra "private"

**3. Usar pela CLI**

    oci os object put -bn demo-aa-ocicli --file <arquivo> --endpoint https://<FQDN-do-private-endpoint>

- Upload funcionou pelo private endpoint, sem passar pelo service gateway ✅

**4. Restringir o access target:** Edit → bucket: demo-aa-console → Update
- O mesmo comando para o demo-aa-ocicli → ❌ erro 403 Forbidden (o bucket não está nos alvos permitidos)

**Formas de controlar o acesso ao private endpoint**
- Access targets (namespace, compartment e bucket)
- NSG (mais granular) ou security list da subnet
- IAM policies com network sources

**Service gateway x private endpoint**

| | Service gateway | Private endpoint |
|---|---|---|
| Onde fica | Na VCN, como uma rota | Um IP privado dentro de uma subnet sua |
| Para onde vai o tráfego | Para os endpoints públicos do Object Storage, pela rede da Oracle | Para um nome DNS privado, sem sair da rede interna |
| Limitar buckets | Não (as policies fazem isso) | Sim, pelos access targets |
| Filtro de rede | Route table + security rules | NSG (só na criação) ou security list |
| Quando usar | O padrão para acesso privado | Quando o compliance exige que a requisição não saia da rede interna |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que a demo usou o instance principal (export OCI_CLI_AUTH=instance_principal): a VM se autentica sozinha, sem nenhuma chave de API guardada nela. É exatamente o que vamos usar no script de backup da A1, como planejamos na aula 15.5.

Para o lab, o service gateway basta: ele é gratuito, simples e já mantém o tráfego fora da internet. O private endpoint é para cenários de compliance mais rígidos, mas vale entender a diferença, porque "service gateway × private endpoint" é um par confuso que cai na prova.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Private endpoint = IP privado na sua subnet para acessar o Object Storage.
- O DNS prefix entra no nome do endpoint, junto com o namespace e a palavra "private".
- Access targets: namespace + compartment + bucket (curinga = todos os buckets do compartment).
- O NSG só pode ser definido na criação.
- Na CLI, use --endpoint com o nome do private endpoint.
- Bucket fora dos access targets = erro 403.
- Há nomes para a API nativa, para o Swift e para a API compatível com S3.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Se o service gateway já mantém o tráfego fora da internet, por que alguém usaria um private endpoint?
2. O que é o DNS prefix, e como ele aparece no nome do endpoint?
3. O que são os access targets, e como deixar o endpoint aberto para todos os buckets de um compartment?
4. Quando é possível associar um NSG ao private endpoint?
5. Como a CLI foi instruída a usar o private endpoint?
6. Por que o segundo upload deu erro 403?
## Referências
- Documentação oficial da OCI: link da página relacionada
