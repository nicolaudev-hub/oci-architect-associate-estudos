# Módulo 18 · Aula 05 — Boot Volumes

> 📅 Data: 2026-12-30 · ⏱️ Duração: 2 min

## Resumo em 3 linhas
O boot volume é o disco do sistema operacional de uma instância. Ele é remoto (fica no serviço de Block Volume, não no servidor físico), criptografado por padrão, durável e permite backup e clone. Pode ser mantido quando a instância é encerrada e, num troubleshooting, pode ser desanexado e anexado a outra instância como um block volume comum, para consertar o sistema "de fora".
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Características**
- Disco de boot remoto, criptografado por padrão
- Desempenho mais rápido e inicialização mais rápida
- Alta durabilidade, para VMs e bare metal
- Suporta backup e clone
- O nível de desempenho pode ser mudado depois da criação (balanced ou higher performance)
- Ao encerrar a instância, o boot volume e os dados podem ser preservados

**Tamanho**

| Sistema | Tamanho padrão (segundo o curso) |
|---|---|
| Linux | 46,6 GB |
| Windows | 47 GB |
| Personalizado | De 50 GB a 32 TB |

**Troubleshooting**
- Desanexar o boot volume da instância (com ela parada)
- Anexá-lo a outra instância como block volume
- Corrigir o problema (um arquivo de configuração, uma chave SSH) e devolvê-lo à instância original  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Você agora tem duas formas de recuperar uma VM que não deixa você entrar:

| Ferramenta | Como funciona | Quando usar |
|---|---|---|
| Console connection (14.18) | Acessa a tela da VM pela serial ou VNC | A VM liga, mas o SSH não funciona (precisa de senha do usuário) |
| Boot volume em outra VM | Monta o disco problemático numa VM saudável | A VM não liga, ou você não tem senha para a console |

A segunda é a técnica clássica de recuperação, que também se usa com servidores físicos (tirar o HD e ligar em outra máquina). Por exemplo: um erro no /etc/fstab que impede o boot pode ser corrigido montando o boot volume em outra VM, editando o arquivo e devolvendo o disco.

Atenção à cota gratuita: cada boot volume de VM Always Free ocupa espaço na cota total de block storage (18.2), inclusive os que você preservou ao apagar instâncias. Confira em Block Storage → Boot volumes se não há algum "esquecido".
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Boot volume = remoto, criptografado por padrão, com backup e clone.
- Pode ser preservado ao encerrar a instância.
- O desempenho pode ser mudado depois da criação.
- Padrão: 46,6 GB (Linux) e 47 GB (Windows). Personalizado: de 50 GB a 32 TB.
- Troubleshooting: desanexar e anexar a outra instância como block volume.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Cite três características dos boot volumes.
2. O que acontece com o boot volume quando você encerra uma instância?
3. Quais são os tamanhos padrão para Linux e Windows? E a faixa de tamanho personalizado?
4. Dá para mudar o desempenho de um boot volume depois da criação?
5. Como usar um boot volume para recuperar uma instância que não dá boot?
## Referências
- Documentação oficial da OCI: link da página relacionada
