# Módulo 07 · Aula 20 — FastConnect Overview - Parte 3

> 📅 Data: 2026-12-22 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A parte 3 revisa o FastConnect em slides e acrescenta uma informação útil para a prova: quando escolher cada modelo de conexão. O modelo com Oracle partner é o mais barato e flexível, o colocation serve para quem já está na FastConnect location, e o third-party serve para quem já trabalha com uma operadora ou não é atendido por nenhum partner.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Revisão rápida**
- Conexão dedicada e privada: o tráfego não passa pela internet
- Banda alta e boa para aplicações sensíveis à latência
- Sem cobrança de egress (saída de dados)

**Os dois tipos de peering (a parte lógica)**

| Peering | O que faz | Precisa de DRG? |
|---|---|---|
| Privado | Estende a infraestrutura on-premises para dentro de uma VCN | ✅ Sim |
| Público | Liga o on-premises aos serviços públicos da OCI sem passar pela internet | ❌ Não |

**Quando escolher cada modelo**

| Modelo | Característica | Quando escolher |
|---|---|---|
| Oracle partner | A conexão física com a OCI já existe. É o mais barato e o mais flexível dos três | Na maioria dos casos |
| Colocation (FastConnect Direct) | Liga a sua gaiola à gaiola da Oracle | Quando você já tem presença na FastConnect location |
| Third-party provider (FastConnect Direct) | Uma operadora de sua escolha leva a conexão física até a FastConnect location | Quando você já trabalha com uma operadora e/ou o seu data center não é atendido por nenhum partner |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Repare que o peering público do FastConnect resolve o mesmo problema que o Service Gateway resolve para quem está dentro da VCN (aula 5.16): chegar aos serviços públicos da Oracle, como o Object Storage, sem passar pela internet. A diferença é de onde vem o tráfego:
- Service Gateway → de dentro da VCN
- Peering público do FastConnect → do data center on-premises

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- FastConnect = sem cobrança de egress.
- Peering privado → VCN, com DRG. Peering público → serviços públicos da OCI, sem DRG e sem internet.
- O modelo com Oracle partner é o mais barato e o mais flexível.
- "Já tem equipamento na FastConnect location" → colocation.
- "O data center não é atendido por nenhum partner" ou "já tem contrato com uma operadora" → third-party provider.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre peering privado e peering público no FastConnect?
2. Qual dos três modelos é o mais barato e o mais flexível?
3. Em que situação o modelo third-party provider é a melhor escolha?
4. Compare o peering público do FastConnect com o Service Gateway.
## Referências
- Documentação oficial da OCI: link da página relacionada
