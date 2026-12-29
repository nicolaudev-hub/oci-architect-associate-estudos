# Módulo 14 · Aula 19 — Infrastructure Maintenance

> 📅 Data: 2026-12-29 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A OCI precisa fazer manutenção nos servidores físicos onde as suas VMs rodam, e tem três formas de tirar as VMs do caminho. A live migration move a VM ligada, quase sem interrupção. A reboot migration reinicia a VM num host saudável, numa data agendada (que você pode antecipar). A migração manual exige que você recrie a instância. Quando o host falha de repente, a OCI tenta recuperar a VM sozinha.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **As 3 formas de migração**

| Tipo | Como funciona | Interrupção | Detalhes |
|---|---|---|---|
| Live migration | A OCI move a VM ligada para um host saudável | Mínima | Só Linux e shapes específicos. Gera um evento de manutenção no início e no fim |
| Reboot migration | Para VMs sem suporte a live migration: a OCI agenda uma data de 14 a 16 dias e avisa. Na data, para a VM, migra e liga de novo | Curta, durante a migração | Você pode reiniciar antes da data para escolher a hora da interrupção |
| Manual migration | Para instâncias sem data no campo de reboot maintenance | Você encerra e recria | Ao encerrar, preserve o boot volume |

**⚠️ Reboot do SO ≠ reboot da instância**
- Reiniciar pelo sistema operacional (sudo reboot) não dispara a migração
- É preciso reiniciar a instância pelo console, pela CLI ou pela API

**Recuperação automática quando o host falha**

| Tipo de VM | O que a OCI faz |
|---|---|
| Standard | Reboot migration automática para um host saudável |
| Dense I/O | Reinicia no mesmo host físico (os discos NVMe locais ficam nele) |
| Dense I/O sem como recuperar no mesmo host | Avisa para você apagar a instância em até 14 dias. Se você não apagar, ela é desabilitada no prazo e apagada nos 7 dias seguintes |

- Em todos os casos, o boot volume e os volumes de dados remotos (block volumes) são preservados
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Isso fecha um ponto da aula 13.9: a opção availability configuration na criação da instância (live migration, reboot ou só notificar) define como a VM se comporta nessas manutenções.

Para o lab, uma automação útil (no estilo da demo 14.14 das preemptibles): uma regra no Events Service para os eventos de manutenção do Compute → Notifications → seu e-mail ou, mais tarde, o seu Telegram. Assim, se a OCI agendar uma reboot migration para a A1 do GPS, você fica sabendo e escolhe a hora de reiniciar, em vez de o GPS cair de surpresa.

Também vale conferir no console a página da instância: se houver uma manutenção agendada, aparece a data no campo "Reboot maintenance".

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Três tipos: live, reboot e manual migration.
- Live migration: interrupção mínima, só Linux e shapes específicos.
- Reboot migration: data agendada de 14 a 16 dias, com aviso. Dá para antecipar.
- O reboot pelo SO não migra. O reboot pelo console, CLI ou API migra.
- Manual: encerrar e recriar, preservando o boot volume.
- Falha de host: standard → reboot migration. Dense I/O → reboot no mesmo host.
- Dense I/O sem recuperação: 14 dias para apagar → desabilitada → apagada em 7 dias. Boot volume e block volumes remotos são preservados.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as três formas de migração durante uma manutenção da OCI?
2. Quais são as limitações da live migration?
3. Quanto tempo de antecedência a OCI dá numa reboot migration? Dá para fazer antes?
4. Por que um sudo reboot não resolve uma reboot migration pendente?
5. Quando é preciso fazer a migração manual, e que cuidado tomar?
6. Como a OCI recupera uma VM standard e uma VM dense I/O quando o host falha?
## Referências
- Documentação oficial da OCI: link da página relacionada
