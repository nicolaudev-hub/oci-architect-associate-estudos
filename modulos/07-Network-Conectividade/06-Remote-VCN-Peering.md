# Módulo 07 · Aula 06 — Remote VCN Peering

> 📅 Data: 2026-12-22 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
O remote VCN peering conecta duas VCNs em regiões diferentes. Assim como no local peering, as instâncias conversam pelos IPs privados e o tráfego não passa pela internet. A diferença é a montagem: cada região precisa do seu próprio DRG, e os dois DRGs se conectam por meio de RPCs (Remote Peering Connections).

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **A arquitetura**

    Região 1                                Região 2
    VCN-1 ── DRG-1 ── RPC-1 ══ conexão ══ RPC-2 ── DRG-2 ── VCN-2

**Componentes, passo a passo**
1. Duas VCNs com CIDRs que não se sobrepõem, em regiões diferentes
2. Um DRG em cada região, ligado (attached) à VCN daquela região → 2 DRGs no total
3. Uma RPC em cada DRG → 2 RPCs
4. A conexão entre as duas RPCs
5. Route tables e security rules nos dois lados (como sempre)

**O que é a RPC?** É o "ponto de conexão" dentro do DRG para o peering remoto. O DRG é o roteador, e a RPC é a "porta" por onde ele se conecta ao DRG da outra região.

**Tenancies**
- O peering (local ou remoto) pode ser entre VCNs da mesma tenancy ou de tenancies diferentes.
- Mas no remoto isso depende da versão do DRG:

| Versão do DRG | Mesma tenancy | Tenancies diferentes |
|---|---|---|
| DRG legado | ✅ | ❌ |
| DRG atualizado (v2) | ✅ | ✅ |

**Comparação com o local peering**

| | Local (com LPG) | Remoto |
|---|---|---|
| Regiões | A mesma | Diferentes |
| Componentes | 2 LPGs + conexão | 2 DRGs + 2 RPCs + conexão |
| Tráfego | Privado | Privado (rede da Oracle, sem internet) |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Um caso de uso real para isso seria recuperação de desastre (DR): ter uma cópia do GPS em outra região (por exemplo, São Paulo e Vinhedo) e sincronizar os dados entre elas por um canal privado.

No seu lab, porém, vale conferir antes de tentar: os recursos Always Free costumam ficar restritos à home region, então montar VMs em uma segunda região pode gerar custo na sua conta PAYG. Para estudar, a demo da próxima aula já mostra o processo inteiro.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Remote peering = regiões diferentes, sempre via DRG + RPC.
- São 2 DRGs (um por região), porque o DRG é um recurso regional.
- Uma RPC em cada DRG, com conexão entre elas.
- CIDRs sem sobreposição, como em todo peering.
- O tráfego é privado e não passa pela internet.
- A RPC foi feita para regiões diferentes, mas tecnicamente também funciona na mesma região.
- Entre tenancies diferentes, só com o DRG atualizado. O legado só faz peering na mesma tenancy.
- Route tables e security rules nos dois lados continuam obrigatórias.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre local e remote VCN peering?
2. Quantos DRGs e quantas RPCs são necessários para parear duas VCNs em regiões diferentes? Por quê?
3. Qual é o papel da RPC?
4. Dá para fazer remote peering entre VCNs de tenancies diferentes? Em que condição?
5. O tráfego do remote peering passa pela internet?
## Referências
- Documentação oficial da OCI: link da página relacionada
