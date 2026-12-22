# Módulo 06 · Aula 2 — Gerenciamento de IP

> 📅 Data: 2026-12-22 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
Na OCI existem dois tipos de IP. O IP privado serve para a comunicação interna: dentro da VCN, entre VCNs pareadas e com a rede on-premises. O IP público é o que torna um recurso alcançável pela internet. E todo IP público é efêmero (temporário) ou reservado (seu, permanente).
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Quando se usa IP privado

Instâncias na mesma VCN, mesmo que estejam em subnets diferentes
Peering: VCNs conectadas, na mesma região ou em regiões diferentes
Rede on-premises, via VPN site-to-site ou FastConnect

VNICs e IPs privados

Instância
├── VNIC primária
│     ├── 1 IP privado primário
│     └── até 32 IPs privados secundários
└── VNIC secundária (opcional)
      ├── 1 IP privado primário
      └── até 32 IPs privados secundários
Cada VNIC: até 33 IPs privados IPv4 (1 primário + 32 secundários)
A VNIC secundária também tem o seu IP primário
Cada IP privado pode receber um IP público, se você quiser

Efêmero × Reservado

	Efêmero	Reservado
Duração	Enquanto a instância existir	Persistente, além da vida da instância
Se a instância for apagada	O IP some	O IP continua seu e pode ser reatribuído
Pode ser atribuído a	Só ao IP privado primário	Ao IP privado primário ou secundário

Um detalhe da transcrição: o instrutor disse que o NAT Gateway é "alcançável pela internet". Ele tem IP público, mas, como você viu na aula 5.14, não aceita conexões iniciadas de fora.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com o lab

Esse é o ponto mais importante para o GPS na A1. Quando você apontar um domínio para a A1:

IP efêmero → se um dia você recriar a instância, o IP muda e o domínio para de funcionar até você atualizar o DNS.
IP reservado → você pode recriar, migrar ou trocar a instância, e o IP continua o mesmo. O DNS não precisa mudar.

Para um serviço com domínio público, o reservado é a escolha profissional. Antes de trocar, confira no console se o IP reservado entra no Always Free ou gera custo. Com orçamento de US$ 1, vale checar.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Até 33 IPs privados por VNIC (1 primário + 32 secundários).
VNIC secundária também tem IP primário.
IP efêmero → só no IP privado primário. Reservado → no primário ou no secundário. Essa diferença é pegadinha frequente.
O efêmero morre com a instância. O reservado sobrevive e pode ir para outra.
Comunicação entre VCNs pareadas e com o on-premises usa IP privado, não público.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Cite três situações em que a comunicação usa IP privado.
Quantos IPs privados uma VNIC pode ter? Como eles se dividem?
Uma VNIC secundária tem IP privado primário?
Qual é a diferença entre IP público efêmero e reservado quanto à duração?
Dá para atribuir um IP efêmero a um IP privado secundário? E um reservado?
## Referências
- Documentação oficial da OCI: link da página relacionada