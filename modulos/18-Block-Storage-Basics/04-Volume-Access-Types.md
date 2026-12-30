# Módulo 18 · Aula 04 — Tipos de acesso ao volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
Um mesmo block volume pode ser conectado a várias instâncias. Os três tipos de acesso definem como: read/write (uma instância só, o padrão), read/write shareable (várias instâncias lendo e gravando) e read-only shareable (várias instâncias só lendo). O cuidado principal: no read/write shareable, o Block Volume não coordena as gravações simultâneas, então é obrigatório usar um sistema de arquivos em cluster (como o OCFS2) para não corromper os dados.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Os 3 tipos de acesso**

| Tipo | Instâncias | Leitura/escrita | Observação |
|---|---|---|---|
| Read/write | Uma só | Leitura e escrita | O padrão. Não compartilhável |
| Read/write shareable | Várias (até 8) | Leitura e escrita | Exige um sistema de arquivos em cluster |
| Read-only shareable | Várias (até 8) | Só leitura | Seguro para compartilhar |

**Por que o sistema de arquivos em cluster?**
- O Block Volume não coordena gravações simultâneas num volume compartilhado
- Um sistema de arquivos comum (ext4, xfs) acha que é o único usando o disco: com duas VMs gravando ao mesmo tempo, os dados se corrompem
- Um sistema de arquivos em cluster, como o OCFS2 (Oracle Cluster File System 2), coordena quem grava o quê
- Precisa ser instalado e configurado antes de usar o volume (há uma demo mais à frente)
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Uma pegadinha comum na vida real: montar o mesmo disco com ext4 em dois servidores "porque o Linux deixou". Os dois enxergam o disco, mas cada um guarda em memória a sua própria visão do sistema de arquivos, e em pouco tempo os dados se corrompem. É por isso que a regra é: compartilhar um disco para escrita = sistema de arquivos em cluster, sempre.

Se você só precisa que várias VMs leiam os mesmos arquivos (por exemplo, os tiles do mapa do GPS em várias instâncias atrás de um load balancer), o read-only shareable resolve sem complicação. E, se precisar que várias VMs gravem nos mesmos arquivos, o File Storage (NFS) costuma ser mais simples que um OCFS2.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Três tipos: read/write (padrão, uma instância), read/write shareable e read-only shareable.
- Shareable: até 8 instâncias (segundo o curso).
- Read/write shareable exige um sistema de arquivos em cluster (ex.: OCFS2).
- O Block Volume não coordena gravações simultâneas.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os três tipos de acesso de um block volume? Qual é o padrão?
2. Quantas instâncias podem compartilhar um volume?
3. Por que o read/write shareable exige um sistema de arquivos em cluster?
4. O que aconteceria se duas VMs montassem o mesmo volume com ext4 e gravassem ao mesmo tempo?
5. Que sistema de arquivos em cluster a aula cita?
## Referências
- Documentação oficial da OCI: link da página relacionada
