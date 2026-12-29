# Módulo 14 · Aula 20 — Shielded Instances

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
As shielded instances protegem as VMs e as instâncias bare metal contra ameaças de baixo nível, como rootkits e bootkits, que infectam o firmware ou o processo de boot e são muito difíceis de detectar. A proteção combina três recursos: Secure Boot, Measured Boot e TPM (Trusted Platform Module). Não tem custo extra, e é ativada no fluxo normal de criação da instância.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Como ativar**
- Fluxo normal de criação da instância
- Imagens e shapes compatíveis aparecem com um ícone de escudo
- Advanced options → ativar Secure Boot e Measured Boot
- Ativar o Measured Boot numa VM ativa automaticamente o TPM virtual

**Os 3 recursos**

| Recurso | O que faz | Onde está disponível |
|---|---|---|
| Secure Boot | Recurso do UEFI que impede bootloaders e sistemas não autorizados de iniciar: componentes sem assinatura válida não rodam | VMs e bare metal |
| Measured Boot | Guarda as "medidas" (hashes) dos componentes do boot (bootloader, drivers, SO) e confere se elas não mudaram de um boot para o outro | Só VMs |
| TPM | Chip de segurança especializado, onde o Measured Boot guarda as medidas com segurança | VMs (TPM virtual) e bare metal |

**PCRs (Platform Configuration Registers)**
- São posições de memória dentro do TPM
- Guardam um valor que resume todas as medidas do boot

**Analogia**
- Secure Boot = o segurança da porta, que só deixa entrar quem tem crachá assinado
- Measured Boot = a câmera que registra quem entrou e compara com o dia anterior
- TPM = o cofre onde as gravações ficam guardadas, sem poder ser alteradas  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Você já mexe com isso no estágio, só que nas máquinas físicas: o Windows 11 exige TPM 2.0 e Secure Boot, o BitLocker guarda as chaves no TPM, e as políticas de compliance do Intune podem exigir que o Secure Boot esteja ativo. Quando você formata uma máquina e precisa ativar o TPM ou o Secure Boot na BIOS, é exatamente esse mecanismo.

É um ótimo gancho de entrevista: "a mesma cadeia de confiança do boot que eu configuro nos notebooks com Intune existe nas VMs da OCI como shielded instances".
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Shielded instances = proteção contra rootkits e bootkits (ameaças no firmware e no boot).
- Secure Boot + Measured Boot + TPM.
- Secure Boot e TPM: VMs e bare metal. Measured Boot: só VMs.
- Measured Boot numa VM → TPM virtual ativado automaticamente.
- Secure Boot é um recurso do UEFI e bloqueia componentes de boot sem assinatura.
- As medidas ficam nos PCRs, dentro do TPM.
- Sem custo extra. Imagens e shapes compatíveis têm o ícone de escudo.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Contra que tipo de ameaça as shielded instances protegem?
2. Quais são os três recursos que formam uma shielded instance?
3. Qual é a diferença entre o Secure Boot e o Measured Boot?
4. Para que serve o TPM, e o que são os PCRs?
5. Qual dos três recursos está disponível só em VMs?
6. O que acontece com o TPM quando você ativa o Measured Boot numa VM?
## Referências
- Documentação oficial da OCI: link da página relacionada
