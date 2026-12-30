# Módulo 18 · Aula 06 — Demo: criação de um Block Volume

> 📅 Data: 2026-12-30 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo cria um block volume pelo console e mostra as escolhas mais importantes: o availability domain, o tamanho e o desempenho. O desempenho cresce com o tamanho do volume até um limite. Para ir além, é preciso aumentar os VPUs (Volume Performance Units), ou deixar o auto-tune ajustar sozinho. Na criação também aparecem a política de backup, a replicação para outro AD ou região e a escolha da chave de criptografia.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Básico:** Storage → Block Volumes → Create block volume
- Conferir a região → nome: demo-bv-01 → compartment → availability domain (Phoenix tem 3) → tags (opcional)

**2. Tamanho e desempenho**
- Padrão: 1 TB (1.024 GB), desempenho Balanced
- Custom: de 50 GB em diante. Quanto maior o volume, maiores o IOPS e o throughput, até um limite por GB (a 2 TB não melhorou mais por GB, segundo a demo)
- Para mais desempenho além do tamanho: mudar os VPUs. A demo mostrou 10 (Balanced) ou de 30 a 120 (desempenho muito alto)

**3. Auto-tune**

| Opção | O que faz |
|---|---|
| Performance-based auto-tune | Você define um desempenho mínimo e um máximo, e a OCI ajusta automaticamente conforme a carga no disco |
| Detached volume auto-tune | Quando o volume está desanexado, o desempenho cai para o menor nível possível (economiza). A demo recomenda deixar sempre ativado |

**4. Outras opções**
- Reservations (não usada na demo)
- Backup policies: podem ser definidas agora ou depois (demo futura)
- Replicação cross-AD ou cross-region: escolher a região e o AD de destino (demo futura)
- Criptografia: chave gerenciada pela Oracle ou pelo cliente

**5. Create** → provisioning → página de detalhes
- A OCI avisa no topo se o volume não tem backup nem replicação configurados  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare que o volume é criado num AD: ele só pode ser anexado a instâncias do mesmo AD. Em São Paulo, que tem um AD só, isso não é problema, mas em regiões com 3 ADs, um volume no AD 1 não se conecta a uma VM no AD 2. É uma pegadinha de prova (e já apareceu na demo 13.18, quando a VM recriada precisou ficar no mesmo AD do boot volume).

Para o lab, o detalhe que importa é o custo: os VPUs mais altos cobram mais por GB. No Always Free, use o tamanho mínimo que você precisa (50 GB), o desempenho Balanced e confira se o total, somado aos boot volumes, fica dentro da cota gratuita.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Um block volume é criado num availability domain específico.
- Padrão: 1 TB, Balanced.
- O desempenho cresce com o tamanho até um limite. Depois disso, só aumentando os VPUs.
- Performance-based auto-tune = ajuste automático entre um mínimo e um máximo.
- Detached volume auto-tune = desempenho mínimo quando desanexado.
- Backup policy e replicação (entre ADs ou regiões) podem ser configuradas na criação ou depois.
- A OCI avisa quando um volume não tem backup nem replicação.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que é preciso escolher um availability domain ao criar um block volume?
2. Qual é o tamanho e o desempenho padrão de um block volume?
3. Como o tamanho do volume afeta o IOPS e o throughput? Até onde?
4. Como conseguir mais desempenho sem aumentar o tamanho?
5. Qual é a diferença entre o performance-based auto-tune e o detached volume auto-tune?
6. Que avisos a OCI mostra depois que o volume é criado?
## Referências
- Documentação oficial da OCI: link da página relacionada
