# Módulo 13 · Aula 12 — Demo: Bring Your Own Image

> 📅 Data: 2026-12-29 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo traz para a OCI uma imagem que não vem da Oracle: uma imagem do Debian 13 (Trixie) no formato QCOW2. O caminho é enviar o arquivo para um bucket do Object Storage, importá-lo como custom image escolhendo o tipo e o modo de inicialização, e depois criar uma instância a partir dela, como qualquer outra.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Criar o bucket:** Storage → Object Storage & Archive Storage → Buckets → Create bucket → imported-images

**2. Enviar a imagem:** bucket → Objects → Upload objects → arrastar o arquivo da imagem (baixado no computador) → Upload

**3. Importar a imagem:** Compute → Custom Images → Import image

| Campo | Valor na demo |
|---|---|
| Nome | debian-13 |
| Sistema operacional | Debian |
| Origem | O bucket (ou uma URL do Object Storage) |
| Tipo da imagem | QCOW2 (as outras opções: VMDK, ou uma imagem exportada da OCI) |
| Modo de inicialização | Paravirtualizado, porque é uma distribuição moderna |

- Lembrando os modos (aula 13.4): emulado = sistema antigo. Paravirtualizado = moderno, de fora da OCI. Nativo = exportado da OCI.
- O progresso aparece em Work requests

**4. Criar a instância**
- A partir da imagem (Actions ou a página de detalhes → Create instance), ou escolhendo a imagem em My images → Custom images na tela de criação
- VCN, subnet e chave SSH, como sempre

**5. Acessar**

    ssh -i ~/.ssh/chave-privada debian@IP-publico
    cat /etc/*release

- O usuário padrão dessa imagem é debian
- O resultado confirma: Debian 13 (Trixie) ✅
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Essa demo usou justamente o sistema do seu PC pessoal, o Debian 13! Se um dia você quiser uma VM na OCI com o mesmo sistema da sua máquina, o caminho é este: baixar a imagem oficial de nuvem do Debian (a versão em QCOW2) e importar.

Dois cuidados:
- A arquitetura precisa bater com o shape: para a A1 (ARM), a imagem precisa ser arm64. Para as E2 (AMD), amd64. É o "desde que o hardware suporte" da aula.
- Confira o limite de armazenamento gratuito do Object Storage na sua conta antes de enviar arquivos grandes (uma imagem pode ter alguns GB).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- O BYOI passa pelo Object Storage: primeiro o upload num bucket, depois a importação.
- A importação aceita o bucket ou uma URL do objeto.
- Tipos aceitos: QCOW2, VMDK ou uma imagem exportada da OCI.
- O modo de inicialização depende da idade e da origem do sistema (emulado, paravirtualizado ou nativo).
- Depois de importada, a imagem funciona como qualquer custom image.
- O usuário padrão depende da imagem: opc no Oracle Linux, ubuntu no Ubuntu, debian no Debian.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Por que a imagem precisa ser enviada para um bucket antes da importação?
2. Quais tipos de imagem a importação aceita?
3. Por que a demo escolheu o modo paravirtualizado?
4. Qual era o usuário padrão da imagem do Debian?
5. Se você quisesse importar uma imagem para usar numa A1, que cuidado teria com a arquitetura?
## Referências
- Documentação oficial da OCI: link da página relacionada
