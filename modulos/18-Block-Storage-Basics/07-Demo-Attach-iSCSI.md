# Módulo 18 · Aula 07 — Demo: anexar um Block Volume a uma instância (iSCSI)

> 📅 Data: 2026-12-30 · ⏱️ Duração: 13 min

## Resumo em 3 linhas
A demo anexa um block volume com iSCSI, das duas formas. Na forma manual, o attachment no console não basta: é preciso rodar dentro da VM os comandos iSCSI que o console fornece, para ela se conectar ao volume. Na forma automática, o plugin Block Volume Management do Oracle Cloud Agent roda esses comandos sozinho, mas exige um dynamic group e uma policy. Para desanexar, a ordem também importa: desmontar → desconectar o iSCSI → desanexar no console.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  **1. Attach pelo volume** (também dá para fazer pela instância, como na demo paravirtualizada)
- Block Volumes → demo-bv-02 → Attached instances → Attach instance
- Tipo: iSCSI → acesso: read/write → instância: bv-demos-01
- CHAP credentials: opcional (autenticação do iSCSI), não usada
- "Use Oracle Cloud Agent to automatically connect to iSCSI-attached volumes": desligado nesta primeira vez
- Device path: escolher um caminho consistente (ex.: /dev/oracleoci/oraclevdc), que não muda entre reboots
- Attach → aviso: o iSCSI exige comandos na instância

**2. Conectar manualmente**
- Volume → Actions → iSCSI commands and information → copiar os comandos de conexão. Eles têm este formato:

    sudo iscsiadm -m node -o new -T <IQN> -p <IP>:3260
    sudo iscsiadm -m node -o update -T <IQN> -n node.startup -v automatic
    sudo iscsiadm -m node -T <IQN> -p <IP>:3260 -l

- Antes: lsblk mostra só os discos antigos. Depois dos comandos: lsblk mostra o disco novo ✅
- Depois: particionar, formatar e montar (como na demo anterior)

**3. Desanexar do jeito certo**

    sudo umount /mnt/demodisk02
    # comandos de desconexão do console (o logout do iSCSI, com -u)

- Só depois: Detach no console (o aviso pede para garantir que o disco foi desmontado)

**4. Automatizar com o Oracle Cloud Agent**
- Dynamic group agent-iscsi, com a regra pelo OCID da instância
- Policy agent-iscsi:

    Allow dynamic-group <domínio>/agent-iscsi to use instances in compartment OCI-AA-Demos
    Allow dynamic-group <domínio>/agent-iscsi to use volume-attachments in compartment OCI-AA-Demos

- Instância → Management → Oracle Cloud Agent → ativar o plugin Block Volume Management
- Esperar de 10 a 15 minutos (mudanças no agente de instâncias que já existem podem demorar)

**5. Attach automático**
- Attach → iSCSI → marcar "Use Oracle Cloud Agent to automatically connect" → mesmo device path → read/write → Attach
- lsblk → o disco aparece sem rodar nenhum comando ✅
- Montar → os arquivos criados antes continuam lá

    sudo mount /dev/oracleoci/oraclevdc1 /mnt/demodisk02
    ls -l /mnt/demodisk02
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Essa é exatamente a rotina de disco que você faz no estágio, com um passo a mais (o iSCSI). Vale fixar a sequência completa de um disco novo no Linux, que vai servir nas próximas demos e no seu trabalho:

    lsblk                                   # ver o disco novo
    sudo parted /dev/sdb mklabel gpt        # tabela de partição
    sudo parted /dev/sdb mkpart primary ext4 0% 100%
    sudo mkfs.ext4 /dev/sdb1                # formatar
    sudo mkdir -p /mnt/dados
    sudo mount /dev/sdb1 /mnt/dados         # montar
    sudo blkid /dev/sdb1                    # UUID para o fstab

E, para montar automaticamente no boot, uma linha no /etc/fstab com o UUID e as opções _netdev,nofail. Com iSCSI, o _netdev é importante: sem ele, o Linux tenta montar o disco antes de a rede subir, e a VM pode travar no boot. Se isso acontecer, as aulas de console connection (14.18) e de boot volume (18.5) mostram como recuperar. 😉
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Attach pelo volume ou pela instância.
- iSCSI = rodar os comandos de conexão na VM (iscsiadm). Os comandos ficam em "iSCSI commands and information".
- Alternativa: o plugin Block Volume Management do Oracle Cloud Agent conecta automaticamente.
- O plugin exige dynamic group + policy (use instances + use volume-attachments).
- CHAP = autenticação opcional do iSCSI.
- Device path consistente = um nome de disco que não muda entre reboots.
- Desanexar: umount → logout do iSCSI → detach no console.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. De que dois lugares do console dá para iniciar um attachment?
2. Por que o disco não apareceu no lsblk logo depois do attach iSCSI?
3. Onde ficam os comandos de conexão e de desconexão do iSCSI?
4. O que o plugin Block Volume Management faz, e que permissões ele exige?
5. Qual é a ordem certa para desanexar um volume iSCSI?
6. Para que serve escolher um device path consistente?
## Referências
- Documentação oficial da OCI: link da página relacionada
