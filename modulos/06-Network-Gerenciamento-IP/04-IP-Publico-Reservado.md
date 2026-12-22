# Módulo 06 · Aula 4 — IP Publico Reservado

> 📅 Data: 2026-12-22 · ⏱️ Duração: 5 min

## Resumo em 3 linhas
O IP público reservado é seu até você apagá-lo. Ele sobrevive à instância, pode ser desassociado e reassociado quando você quiser, vale para a região inteira e acompanha o IP privado ao qual está ligado.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  Criação

Criado um de cada vez
Campos: nome, compartment e origem do IP (na aula, Oracle; a outra opção é um pool BYOIP, tema da próxima aula)

Limite: 50 IPs públicos reservados por região

Ciclo de vida

Criar → Associar → Desassociar → volta ao pool da tenancy → Reassociar...
                                                   ↓
                                Só some quando VOCÊ apagar
Nunca é apagado automaticamente
Ao desassociar, ele volta ao pool de IPs reservados da tenancy, pronto para outro recurso

Escopo regional: pode ser associado a um IP privado em qualquer AD da região.

Acompanha o IP privado: se você mover um IP privado secundário da VNIC 1 para a VNIC 2, o IP reservado vai junto.  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com o lab

O roteiro para trocar o IP da A1 quando chegar a hora do GPS com domínio:

Networking → IP Management → Reserved Public IPs → Reserve → nome (ex.: ip-gps-a1), compartment, origem Oracle
Instância A1 → Attached VNICs → VNIC primária → IPv4 Addresses → Edit
Trocar de "Ephemeral public IP" para "No public IP" e salvar (o efêmero é liberado)
Edit de novo → "Reserved public IP" → escolher o ip-gps-a1
Apontar o DNS do domínio para o novo IP

⚠️ Entre os passos 3 e 4, a A1 fica sem IP público por alguns instantes, e o IP muda. O seu acesso administrativo pelo Tailscale não é afetado, mas qualquer coisa que use o IP público antigo para de funcionar. Faça isso antes de configurar o domínio, e não depois.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Limite: 50 reservados por região.
Criação um por vez.
Nunca é apagado automaticamente, nem quando desassociado, nem quando a instância é terminada.
Desassociou → volta para o pool da tenancy.
Escopo regional, válido para qualquer AD da região.
Move junto com o IP privado entre VNICs.
A aula também cita segurança: com IP reservado, você controla exatamente quando um recurso fica exposto, associando e desassociando conforme a necessidade.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Quantos IPs públicos reservados você pode ter por região?
O que acontece com um IP reservado quando você o desassocia de uma instância?
Um IP reservado criado no AD-1 pode ser usado por uma instância no AD-2 da mesma região?
Se você mover um IP privado secundário para outra VNIC, o que acontece com o IP reservado associado a ele?
## Referências
- Documentação oficial da OCI: link da página relacionada