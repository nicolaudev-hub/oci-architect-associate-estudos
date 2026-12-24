# Módulo 07 · Aula 22 — FastConnect com um provedor terceiro

> 📅 Data: 2026-12-23 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
No modelo third-party, você contrata uma operadora que não é parceira da Oracle, e ela faz a conexão física até os equipamentos da Oracle na FastConnect location. Por isso o processo tem etapas que o modelo com partner não tem: criar os objetos de cross-connect na OCI, receber a LOA, repassá-la à operadora e, depois do cabeamento pronto, ativar os cross-connects antes de criar os virtual circuits.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Duas conexões físicas**

    Data center ──(1)── operadora ──(2: cross-connect de fibra)── [edge da Oracle na FastConnect location] ── OCI

1. Do data center até a operadora
2. O cross-connect de fibra que a operadora instala na FastConnect location em seu nome

**Quando usar este modelo:** quando você já tem relacionamento com uma operadora ou quando nenhum Oracle partner atende o seu data center.

**O passo a passo**
1. Se for usar virtual circuit privado, criar um DRG
2. Criar o cross-connect group e os cross-connects na OCI
3. Receber a LOA da Oracle e repassá-la à operadora
4. A operadora pede o cabeamento na FastConnect location
5. Conferir que os níveis de luz da fibra estão bons e as interfaces estão "up" em cada cross-connect
6. Ativar cada cross-connect. A ativação avisa a Oracle que o cabo físico está pronto
7. Criar um ou mais virtual circuits
8. Configurar os roteadores de borda com as informações de BGP
9. Pingar o IP BGP da Oracle e confirmar que a sessão BGP está estabelecida
10. Testar a conexão

**Partner × third-party: o que muda no processo**

| Etapa | Oracle partner | Third-party provider |
|---|---|---|
| Criar cross-connect group e cross-connects | ❌ (o partner já tem) | ✅ |
| LOA | ❌ | ✅ repassada à operadora |
| Ativar os cross-connects | ❌ | ✅ |
| Criar os virtual circuits | ✅ e entregar o OCID ao partner | ✅ depois da ativação |
| Sessão BGP | Com a Oracle ou com o partner | Com a Oracle |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
Uma forma de lembrar a ordem: primeiro o físico, depois o lógico. Você cria o objeto do cabo (cross-connect), o cabo é instalado de verdade, você ativa o cabo e só então cria os caminhos lógicos (virtual circuits) que vão passar por ele. Não faz sentido criar a "faixa" antes de a "estrada" existir.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- A operadora é responsável pela conexão física entre o on-premises e os equipamentos da Oracle.
- A LOA vem depois de criar o cross-connect group e os cross-connects.
- Você repassa a LOA à operadora, que pede o cabeamento.
- A ativação do cross-connect avisa a Oracle que a fibra está pronta. Só depois disso você cria os virtual circuits.
- DRG só para virtual circuit privado (como em todos os modelos).
- Validação: luz da fibra + interfaces "up" → ativar → BGP → teste.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quando faz sentido usar um third-party provider em vez de um Oracle partner?
2. Quais são as duas conexões físicas nesse modelo?
3. Em que momento a Oracle emite a LOA, e o que você faz com ela?
4. O que significa ativar um cross-connect? Em que momento isso é feito?
5. Cite duas etapas que existem no modelo third-party e não existem no modelo com partner.
## Referências
- Documentação oficial da OCI: link da página relacionada
