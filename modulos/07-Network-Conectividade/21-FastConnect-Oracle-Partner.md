# Módulo 07 · Aula 21 — FastConnect com um Oracle Partner

> 📅 Data: 2026-12-22 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
No modelo com Oracle partner, o partner já tem cross-connects redundantes com os equipamentos de borda da Oracle na FastConnect location. Por isso não há LOA. O seu trabalho é contratar o partner, criar os virtual circuits na OCI, passar o OCID deles para o partner e configurar o seu equipamento com as informações de BGP. A aula mostra esse passo a passo completo.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **A arquitetura**

    Data centers (CPE) ── rede do partner ══ cross-connects redundantes ══ [edge da Oracle] ── OCI (VCN)

**O passo a passo**
1. Contratar a conexão com o Oracle partner (o prazo varia conforme o partner)
2. Se for usar virtual circuit privado (private peering), criar um DRG
3. Criar um ou mais virtual circuits na OCI. Cada um gera um OCID
4. Passar o OCID de cada virtual circuit para o partner, que configura o lado dele
5. Configurar o seu equipamento de borda (CPE) com as informações de BGP
6. Conferir a camada física: os níveis de luz (light levels) da fibra estão bons e as interfaces estão "up"
7. Conferir o BGP, conforme o cenário (veja abaixo)
8. Testar a conexão

**Dois cenários de sessão BGP**

| A sessão BGP vai do seu edge até... | Como validar |
|---|---|
| A Oracle | Pingar o IP BGP da Oracle e confirmar que a sessão BGP está estabelecida |
| O partner | Pingar o edge do partner, confirmar a sessão BGP com o partner e depois pingar o IP BGP da Oracle |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Repare que a validação segue a mesma lógica de troubleshooting que você já usa: de baixo para cima. Primeiro o físico (o cabo e a interface estão "up"?), depois a rede (o ping responde?), depois o protocolo (a sessão BGP subiu?) e, por fim, a aplicação (o tráfego passa?). É o modelo de camadas aplicado na prática, e serve para qualquer problema de rede.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O partner já tem cross-connects redundantes com a Oracle, por isso não há LOA.
- DRG só é necessário para virtual circuit privado.
- Cada virtual circuit gera um OCID, e é esse OCID que você entrega ao partner.
- A sessão BGP pode terminar na Oracle ou no partner, e isso muda a configuração e a validação.
- Validação de baixo para cima: primeiro a camada física (luz da fibra e interfaces), depois o BGP, depois o teste final.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que o modelo com Oracle partner não precisa de LOA?
2. Em que caso é preciso criar um DRG?
3. O que você entrega ao partner depois de criar os virtual circuits?
4. Quais são os dois cenários possíveis para a sessão BGP? Como você valida cada um?
5. O que você confere na camada física antes de testar o BGP?
## Referências
- Documentação oficial da OCI: link da página relacionada
