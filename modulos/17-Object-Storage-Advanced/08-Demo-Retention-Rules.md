# Módulo 17 · Aula 08 — Demo: Retention Rules (time-bound e indefinite)

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
A demo cria uma retention rule time-bound de 20 dias, mostra que tentar apagar um objeto protegido gera erro e, depois, adiciona uma regra indefinite no mesmo bucket. Esse é o cenário de evidência forense: um arquivo que precisa ser preservado sem prazo definido. A regra indefinite tem prioridade e mantém o objeto protegido mesmo depois que os 20 dias da outra regra terminarem.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Onde fica:** Bucket demo-aa-console → aba Policies → Retention rules → Create rule

**2. Regra time-bound**
- Nome + tipo: Time-bound
- Retention duration: um número inteiro (20) + unidade: dias ou anos
- Retention rule lock (não usado na demo): exige um período de teste de pelo menos 14 dias. Depois disso, a regra fica travada e, com o bucket tendo objetos, não pode mais ser removida
- Create

**3. Testar:** Objects → tentar apagar um objeto → erro: existe uma retention rule
- O objeto não pode ser apagado até os 20 dias passarem

**4. Regra indefinite** (cenário: o arquivo virou evidência forense)
- Create rule → tipo Indefinite → Create
- Não precisa editar nem remover a regra de 20 dias
- A indefinite é mais forte e é avaliada primeiro: o objeto fica protegido até essa regra ser apagada

**Os dois tipos lado a lado**

| | Time-bound | Indefinite |
|---|---|---|
| Duração | Número inteiro + dias ou anos | Sem data |
| Lock | Opcional (com espera mínima de 14 dias) | Não tem |
| Termina quando | O prazo passa (contado da última modificação) | A regra é apagada |
| Exemplo da demo | 20 dias | Evidência forense |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O cenário forense da demo conversa com o seu interesse em segurança (Blue Team): quando acontece um incidente, a primeira coisa é preservar as evidências (logs, imagens de disco, arquivos suspeitos), para que ninguém, nem o atacante nem alguém do time por engano, possa alterá-las. Um bucket com uma retention rule indefinite é uma forma simples de fazer isso na nuvem.

É um bom exemplo para entrevista: "num incidente, eu guardaria os logs num bucket com retention rule indefinite, para garantir a cadeia de custódia das evidências".

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- As retention rules ficam na aba Policies do bucket.
- Unidades de tempo: dias ou anos.
- O lock tem um período de teste de pelo menos 14 dias. Depois, não pode mais ser removido (com o bucket tendo objetos).
- Apagar um objeto protegido = erro.
- Um bucket pode ter várias regras. A indefinite tem prioridade sobre a time-bound.
- Evidência forense ou legal hold → indefinite.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde se criam as retention rules de um bucket?
2. Quais unidades de tempo uma regra time-bound aceita?
3. O que aconteceu ao tentar apagar um objeto protegido?
4. Por que a demo criou uma regra indefinite em vez de editar a regra de 20 dias?
5. Qual é o período mínimo de teste antes de um lock valer?
## Referências
- Documentação oficial da OCI: link da página relacionada
