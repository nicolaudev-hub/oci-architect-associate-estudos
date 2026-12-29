# Módulo 13 · Aula 04 — Import, Export e BYOI

> 📅 Data: 2026-12-29 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
As custom images podem ser exportadas e importadas, e isso permite levá-las para outras regiões e outras tenancies, sempre passando pelo Object Storage. Na importação, você escolhe um modo de inicialização (emulação, paravirtualizado ou nativo) conforme a origem da imagem. O BYOI usa o mesmo mecanismo para trazer VMs de fora da OCI, nos formatos QCOW2 ou VMDK.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Import/export de imagens**
- Serve para compartilhar custom images entre regiões e entre tenancies
- Quem faz o transporte é o Object Storage

**Os 3 modos de inicialização (launch modes) na importação**

| Modo | Para imagens... |
|---|---|
| Emulação (emulation) | Criadas fora da OCI, de máquinas físicas ou virtuais antigas, que não suportam drivers paravirtualizados |
| Paravirtualizado (paravirtualized) | Criadas fora da OCI, mas que suportam drivers paravirtualizados |
| Nativo (native) | Que foram exportadas da própria OCI |

(Drivers paravirtualizados são drivers "conscientes" de que estão numa VM, e por isso conversam com o hardware virtual de forma mais rápida do que a emulação.)

**Replicar uma imagem para outra região: o passo a passo**

    1. Exportar a imagem para um bucket do Object Storage na MESMA região da imagem
    2. Copiar a imagem para um bucket na região de DESTINO
    3. Pegar o caminho (URL) do objeto da imagem
    4. Importar a imagem na região de destino

**BYOI (Bring Your Own Image)**
- Exportar VMs do seu ambiente de virtualização atual e importá-las direto na OCI como custom image
- Formatos aceitos: QCOW2 ou VMDK
- Depois, é só criar uma instância a partir dessa custom image
- Benefícios: ajuda em projetos de migração de VMs para a nuvem, suporta sistemas operacionais antigos e novos, incentiva a experimentação e aumenta a flexibilidade
- ⚠️ Você precisa cumprir todos os requisitos de licença do sistema e dos programas  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Os dois formatos do BYOI vêm dos dois mundos de virtualização mais comuns:
- QCOW2 → KVM/QEMU, muito usado em Linux (inclusive no Proxmox)
- VMDK → VMware

Se um dia você tiver uma VM montada em casa (por exemplo, no VirtualBox ou no KVM do Debian), dá para levá-la para a OCI convertendo o disco para um desses formatos.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Import/export → compartilhar imagens entre regiões e tenancies, via Object Storage.
- Emulação = VMs antigas, sem drivers paravirtualizados.
- Paravirtualizado = VMs de fora da OCI que suportam esses drivers.
- Nativo = imagens exportadas da OCI.
- Replicar entre regiões: exportar para um bucket local → copiar para um bucket no destino → importar pela URL.
- Formatos do BYOI: QCOW2 e VMDK.
- Licenças: a responsabilidade é sua.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Para que serve o import/export de imagens? Que serviço faz o transporte?
2. Quais são os 3 modos de inicialização na importação, e quando usar cada um?
3. Descreva o passo a passo para levar uma custom image de uma região para outra.
4. Quais formatos de imagem o BYOI aceita?
5. De quem é a responsabilidade pelas licenças de uma imagem trazida via BYOI?
## Referências
- Documentação oficial da OCI: link da página relacionada
