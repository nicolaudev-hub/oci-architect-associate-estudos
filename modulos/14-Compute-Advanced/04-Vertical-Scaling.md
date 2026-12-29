# Módulo 14 · Aula 04 — Compute Vertical Scaling

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
A escalabilidade vertical muda o shape de uma instância (mais ou menos OCPUs e memória) sem recriar a VM nem reinstalar as aplicações. Scale up aumenta o desempenho, scale down economiza custo. O preço é um reboot: se a instância estiver ligada, ela reinicia durante a troca de shape.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como fazer:** Instância → Edit → Edit shape

**O que NÃO muda e o que muda**

| Não é afetado | É afetado |
|---|---|
| IP privado e IP público | Número de OCPUs |
| Volumes anexados (volume attachments) | Memória |
| VNICs anexadas (VNIC attachments) | Banda de rede |
| | Número máximo de VNICs |

**Limitações**
- A série do shape e a imagem atuais definem para quais shapes você pode mudar
- Se a instância estiver ligada, ela reinicia durante a mudança

**Automatizar**
- Monitoring (métrica) → Alarm (quando a métrica passa de um limite) → Notifications → Function, que muda o shape da VM
- Lembre que ainda haverá reboot a cada mudança  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Escalar a A1 é um bom exemplo: dentro do Always Free (4 OCPUs e 24 GB no total), você pode redistribuir os recursos entre as VMs ARM sem recriá-las, só trocando OCPU e memória no Edit shape. O IP público reservado continua o mesmo, então o DNS e os acessos não quebram.

Mas o reboot conta: o GPS ficaria fora do ar por um ou dois minutos. Por isso, em produção, a escalabilidade vertical é feita numa janela de manutenção. Se não pode haver interrupção nenhuma, o caminho é a horizontal (várias instâncias atrás de um load balancer).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Vertical = mudar o shape da mesma instância (scale up / scale down).
- Os IPs (privado e público), os volumes e as VNICs continuam os mesmos.
- Mudam: OCPUs, memória, banda de rede e o máximo de VNICs.
- A série do shape e a imagem limitam os shapes de destino.
- Escalar uma VM ligada causa reboot.
- Automatização: Monitoring → Alarm → Notifications → Functions.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que é escalabilidade vertical? Dê um motivo para fazer scale up e um para scale down.
2. O que acontece com os IPs e os volumes de uma instância depois de mudar o shape?
3. Além de OCPU e memória, o que mais muda?
4. O que limita os shapes para os quais você pode mudar?
5. Como você automatizaria a escalabilidade vertical na OCI?
6. Qual é o efeito colateral de mudar o shape de uma instância ligada?
## Referências
- Documentação oficial da OCI: link da página relacionada
