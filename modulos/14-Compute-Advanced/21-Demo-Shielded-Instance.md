# Módulo 14 · Aula 21 — Demo: criar uma Shielded Instance

> 📅 Data: 2026-12-29 · ⏱️ Duração: 10 min

## Resumo em 3 linhas
A demo cria uma shielded instance, grava as medidas de referência do boot (as golden measurements) e depois adultera a VM de propósito. Ao reiniciar, o Secure Boot bloqueia a inicialização porque um componente do boot não tem assinatura válida, e o console passa a mostrar a shielded instance como inactive. É a proteção funcionando na prática.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **1. Escolher a imagem e o shape**
- Imagem: qualquer uma marcada como shielded na coluna de segurança (a demo usou Oracle Linux 9)
- Shape: também precisa ser marcado como shielded. AMD e Intel sim. ⚠️ ARM (Ampere) não
- Com um shape incompatível, o toggle de shielded instance fica bloqueado
- A demo usou o E5.Flex

**2. Ativar:** Security → Shielded instance → três opções
- Secure Boot, Measured Boot e TPM
- Measured Boot e TPM andam juntos: ativar um ativa o outro
- O Secure Boot é opcional, mas a proteção completa exige os três

**3. Estado depois da criação**
- Details → Shielded instance: provisioning
- Security → os 3 recursos ativos e os PCRs ainda sem valores

**4. Gravar as medidas de referência**
- Security → Reset golden measurements → Reset → atualizar a página → os PCRs ganham valores
- Details → Shielded instance: active ✅
- Na prática, isso deve ser automatizado e feito depois de atualizar o kernel e os pacotes, quando a máquina já está num estado estável

**5. Adulterar e testar**
- Por SSH, a VM foi adulterada (a demo não mostra o comando)
- OS Management → Launch Cloud Shell connection (a console da aula 14.18, para ver o boot) → Reboot instance
- O boot trava no EFI: "The EFI executable failed to load. It's not signed, or the signature did not match the entries in the DB"
- Details → Shielded instance: inactive, "Secure Boot or Measured Boot validation failed"

**Os estados da shielded instance**

| Estado | Significado |
|---|---|
| Provisioning | Ativada, mas ainda sem as golden measurements |
| Active | Medidas gravadas e boot validado |
| Inactive | A validação do Secure Boot ou do Measured Boot falhou   |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare como a demo usou junto o que você viu nas aulas anteriores: a console connection (14.18) para investigar um boot que falhou. É assim que os recursos se combinam no troubleshooting real.

E fica uma pegadinha prática: atualizar o kernel muda as medidas do boot. Se ninguém refizer as golden measurements depois de uma atualização, o Measured Boot vai acusar diferença. Por isso, a OCI recomenda automatizar esse passo junto do processo de patches (o que liga esta aula ao OS Management Hub).

No seu lab, a A1 (ARM) não pode ser shielded. A E2.1.Micro é AMD, então confira se o shape aparece com o ícone de escudo antes de planejar um teste.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Imagem e shape precisam ser compatíveis (ícone de escudo). Shapes ARM não são compatíveis.
- Measured Boot e TPM são ativados juntos.
- Os PCRs não são preenchidos sozinhos: é preciso fazer o Reset golden measurements (de preferência de forma automatizada).
- Refaça as golden measurements depois de atualizar o kernel ou pacotes do boot, para não gerar alarme falso.
- Se a validação falhar, a instância não inicia e o status vira inactive.
- A console connection serve para ver onde o boot travou.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que cuidados ao escolher a imagem e o shape de uma shielded instance? Dá para usar ARM?
2. Por que a instância ficou em provisioning depois de criada? O que foi preciso fazer?
3. O que são as golden measurements, e quando elas devem ser refeitas?
4. O que aconteceu no boot depois que a VM foi adulterada?
5. Que status a instância mostrou depois da falha?
6. Por que a demo abriu uma console connection antes de reiniciar?
## Referências
- Documentação oficial da OCI: link da página relacionada
