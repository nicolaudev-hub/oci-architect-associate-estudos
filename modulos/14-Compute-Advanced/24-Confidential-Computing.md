# Módulo 14 · Aula 24 — Confidential Computing

> 📅 Data: 2026-12-29 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O confidential computing protege os dados **em uso**, enquanto estão sendo processados na memória, o que é o terceiro estado dos dados depois de "em repouso" e "em trânsito". Antes, tudo o que estava na memória ficava em texto puro. Com processadores AMD EPYC, a memória da VM é criptografada com uma chave exclusiva que fica só dentro do próprio processador: nem o hypervisor nem a Oracle têm acesso a ela. Não exige mudar a aplicação, e o impacto no desempenho é pequeno ou nenhum.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os três estados dos dados**

| Estado | Exemplo de proteção |
|---|---|
| Em repouso (at rest) | Criptografia dos volumes (chave da Oracle ou sua) |
| Em trânsito (in transit) | TLS, IPsec, criptografia em trânsito dos volumes |
| Em uso (in use) | Confidential computing: memória criptografada no hardware |

**Como funciona**
- Protege, no nível do hardware, os dados e a aplicação que está processando esses dados (os dois ficam criptografados e isolados)
- Reduz a lista de partes em quem é preciso confiar: sistema operacional, parceiros e administradores
- Tecnologia AMD Infinity Guard, presente nos processadores AMD EPYC de 2ª e 3ª geração (shapes E3 e E4):

| Recurso AMD | Usado em |
|---|---|
| SEV (Secure Encrypted Virtualization) | VMs confidenciais |
| SME (Secure Memory Encryption) | Bare metal confidencial |

**Shapes suportados (exemplos do slide)**

| Tipo | Shapes | Imagens |
|---|---|---|
| VM | VM.Standard.E4.Flex, VM.Standard.E3.Flex | Oracle Linux 7.x ou 8.x (platform images) |
| Bare metal | BM.DenseIO.E4.128, BM.Standard.E4.128, BM.Standard.E3.128 | Qualquer platform image |

**Benefícios**
- Isolamento com criptografia em tempo real: uma chave por VM, gerada na criação da VM
- A chave fica só no AMD Secure Processor (parte da CPU) e não é acessível pela VM, pelo hypervisor nem pela OCI
- Não exige mudança na aplicação
- Pouco ou nenhum impacto no desempenho  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
"Em repouso, em trânsito e em uso" é uma pergunta clássica de entrevista de segurança em cloud. Uma boa resposta mostra uma proteção para cada estado. Por exemplo, no seu lab:
- Em repouso: os boot volumes já são criptografados por padrão.
- Em trânsito: HTTPS com o Caddy na migração do GPS.
- Em uso: confidential computing (que você conhece em teoria, mas não está no Always Free).

E a lista de pares confusos do módulo 14 ganhou dois itens:
- Shielded × Confidential: proteger o boot × proteger a memória
- Compute cluster × Cluster network: individual × pool
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Confidential computing = dados em uso, criptografados na memória.
- AMD EPYC: SEV para VMs e SME para bare metal.
- Shapes E3 e E4 (AMD de 2ª e 3ª geração).
- VMs confidenciais: só com Oracle Linux 7.x ou 8.x. Bare metal: qualquer platform image.
- Uma chave por VM, criada na criação da VM, guardada no AMD Secure Processor, inacessível até para a Oracle.
- Não muda a aplicação. Pouco ou nenhum impacto de desempenho.
- Não confundir com shielded instances (14.20): shielded protege o boot (firmware e bootloader). Confidential protege a memória durante o uso.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os três estados dos dados, e qual deles o confidential computing protege?
2. Qual é a diferença entre o SEV e o SME?
3. Em que shapes e processadores o confidential computing está disponível?
4. Onde fica a chave de criptografia de uma VM confidencial, e quem pode acessá-la?
5. É preciso mudar a aplicação para usar confidential computing?
6. Qual é a diferença entre uma shielded instance e uma instância com confidential computing?
## Referências
- Documentação oficial da OCI: link da página relacionada
