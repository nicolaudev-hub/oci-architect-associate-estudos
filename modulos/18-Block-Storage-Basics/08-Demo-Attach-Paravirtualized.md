# Módulo 18 · Aula 08 — Demo: anexar um Block Volume a uma instância (paravirtualizado)

> 📅 Data: 2026-12-30 · ⏱️ Duração: 13 min

## Resumo em 3 linhas
A demo anexa um block volume pela instância, com attachment paravirtualizado. Diferente do iSCSI, o disco aparece no lsblk logo depois do attach, sem nenhum comando de conexão. Depois, faz o preparo completo no Linux: partição com parted (GPT), sistema de arquivos XFS, montagem e uma linha no /etc/fstab para montar no boot. Antes de reiniciar, testa o fstab com mount -a.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Ver os discos antes:** SSH na instância → lsblk → só o boot volume (sda)

**2. Attach pela instância:** Compute → instância → Storage → Attached block volumes → Attach block volume
- Escolher o volume (pelo OCID ou na lista), que mostra a performance, o IOPS e o throughput
- Attachment type:

| Opção | O que faz |
|---|---|
| Recommended | A OCI escolhe o melhor tipo, conforme o tamanho e o desempenho do volume |
| Custom | Você escolhe: iSCSI ou paravirtualizado (a demo usou paravirtualizado) |

- Criptografia em trânsito (opcional)
- Device path: consistente entre reboots e entre novos volumes (se não escolher, a OCI define)
- Acesso: read/write (padrão), read/write shareable ou read-only shareable → Attach

**3. Conferir:** lsblk → o disco novo já aparece, sem comandos extras ✅

**4. Particionar com o parted**

    sudo parted /dev/oracleoci/oraclevdb
    (parted) print
    (parted) mklabel gpt
    (parted) mkpart
    # nome: vazio | tipo: xfs | início: 1 (MB) | fim: 100%
    (parted) print
    (parted) quit

- parted, e não fdisk, para discos acima de 2 TB: o fdisk foi feito para MBR, que tem limite de 2 TB. O GPT não tem esse limite
- O tamanho pode parecer diferente do console (1.100 GB no parted para 1 TB no console): GB (base 10) × GiB (base 2)

**5. Formatar e montar**

    sudo mkfs.xfs /dev/oracleoci/oraclevdb1
    sudo mkdir /mnt/demodisk01
    sudo mount /dev/oracleoci/oraclevdb1 /mnt/demodisk01
    sudo touch /mnt/demodisk01/test.txt

**6. Montar no boot (persistente)**

    sudo vim /etc/fstab
    # linha no formato da documentação, algo como:
    # /dev/oracleoci/oraclevdb1  /mnt/demodisk01  xfs  defaults,_netdev,nofail  0 2
    sudo systemctl daemon-reload
    sudo umount /mnt/demodisk01
    sudo mount -a          # testa o fstab: se montar sem erro, está certo

- Com o mount -a funcionando, é seguro reiniciar

**iSCSI x paravirtualizado na prática (18.7 x 18.8)**

| | iSCSI | Paravirtualizado |
|---|---|---|
| Disco aparece no lsblk | Só depois dos comandos iscsiadm (ou do plugin do agente) | Logo depois do attach |
| Desanexar | umount → logout iSCSI → detach | umount → detach |
 |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Os dois passos finais da demo são hábitos de ouro em administração de servidores:
- Usar o device path consistente (/dev/oracleoci/...) ou o UUID no fstab, nunca /dev/sdb: os nomes sdb e sdc podem trocar de lugar entre reboots quando você adiciona discos, e aí o fstab monta o disco errado (ou não monta).
- Testar com mount -a antes de reiniciar: um erro no fstab pode impedir o boot. Com o nofail, a VM sobe mesmo que o disco não monte.

Isso se liga ao que você faz no estágio: é exatamente o procedimento de adicionar um disco a um servidor Linux, só que o "disco" foi criado no console.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Attachment type: Recommended (a OCI escolhe) ou Custom.
- Paravirtualizado: o disco aparece direto, sem comandos de conexão.
- Device path consistente = o mesmo nome entre reboots.
- Discos acima de 2 TB: parted + GPT (o MBR tem limite de 2 TB).
- Depois de anexar: particionar → formatar → montar → fstab.
- Teste o fstab com mount -a antes de reiniciar.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Qual é a diferença entre os attachment types Recommended e Custom?
2. Por que o disco já apareceu no lsblk logo depois do attach?
3. Por que usar o parted em vez do fdisk em discos acima de 2 TB?
4. Quais são os passos para deixar um disco novo pronto para uso no Linux?
5. Para que servem o systemctl daemon-reload e o mount -a depois de editar o fstab?
6. Por que é melhor usar o device path consistente (ou o UUID) no fstab em vez de /dev/sdb?
## Referências
- Documentação oficial da OCI: link da página relacionada
