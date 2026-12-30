# Módulo 20 · Aula 04 — Demo: criar e montar um file system

> 📅 Data: 2026-12-30 · ⏱️ Duração: 13 min

## Resumo em 3 linhas
A demo cria, numa única tela, as três peças do File Storage: o file system (num AD), o export (com o export path e as opções de segurança) e o mount target (numa subnet, com IP e hostname). Depois, libera as portas do NFS com uma security list separada, monta o file system numa instância Oracle Linux 9 com os comandos que o próprio console fornece e cria um arquivo para testar.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Começar:** Storage → File Systems → Create file system
- Tipo:

| Tipo | Uso |
|---|---|
| NFS | Um file system normal, exportado para os clientes montarem |
| Replication | Um file system não exportado, usado como destino de uma replicação |

**2. File system**
- Nome: FileSystem-demo01 (o padrão vem com um timestamp) → compartment
- Availability domain: o file system pertence a um AD (Phoenix → AD 3)
- Criptografia: chave da Oracle (padrão) ou do cliente
- Snapshot policy: opcional (nenhuma na demo)
- Resource locks:

| Lock | Efeito |
|---|---|
| No lock | Sem restrições |
| Delete | Bloqueia as chamadas de API que apagariam o recurso |
| Full | Bloqueia qualquer modificação (o recurso fica "somente leitura") |

**3. Export**
- Export path: o caminho do file system dentro do mount target. A demo usou /FileSystem-demo01 (um mesmo file system pode ter vários exports, com paths diferentes)
- Use secure export options: obriga o cliente a usar portas privilegiadas, o que exige root no cliente (mais controle sobre quem monta)
- LDAP para a lista de grupos: permite buscar os grupos UNIX secundários num servidor LDAP ou com Kerberos (não usado)
- Resource locks também no export

**4. Mount target (o endpoint NFS)**
- Criar um novo: MountTarget-demo01 → compartment → VCN demovcn01 → subnet pública (poderia ser qualquer subnet)
- O acesso é por IP: outras VCNs ou redes on-premises podem acessar, se tiverem rota e permissão
- Segurança: NSG ou security lists (a demo usou security lists)
- IP: automático ou escolhido. Hostname: opcional (sem ele, a montagem usa o IP). A demo usou demonfs01
- Resource locks também no mount target → Create

**5. Comandos de montagem:** file system → Exports → o export path → Mount commands
- "Learn more" mostra as regras de segurança para cada cenário (aqui: mount target e instância na mesma subnet)

**6. Liberar o NFS:** a demo criou uma security list separada, nfs-rules, com as regras do cenário → subnet pública → adicionar a nfs-rules

**7. Montar na instância (Oracle Linux 9)**

    rpm -q nfs-utils                 # o cliente NFS já vem instalado no Oracle Linux 9 da OCI
    sudo mkdir -p /mnt/FileSystem-demo01
    sudo mount <IP-ou-hostname>:/FileSystem-demo01 /mnt/FileSystem-demo01
    df -h
    sudo touch /mnt/FileSystem-demo01/demo.txt  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare na boa prática de criar uma security list separada só para o NFS (nfs-rules). É mais fácil de entender, revisar e remover depois do que misturar as regras do NFS com as outras regras da subnet. É o mesmo princípio que usamos com o NSG do OCFS2 (18.9): regras agrupadas por função.

E a montagem com mount só vale até o próximo reboot. Para ficar permanente, é uma linha no /etc/fstab, com as opções de rede, algo como:

    <IP>:/FileSystem-demo01  /mnt/FileSystem-demo01  nfs  defaults,_netdev,nofail  0 0

O _netdev aparece de novo: o NFS depende da rede, como o iSCSI (18.7).
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Tipos de file system: NFS ou replication (não exportado, destino de uma replicação).
- O file system pertence a um AD.
- Resource locks: no lock, delete ou full, no file system, no export e no mount target.
- Um file system pode ter vários exports, com export paths diferentes.
- Secure export options = portas privilegiadas = o cliente precisa de root.
- O mount target fica numa subnet, com IP (automático ou escolhido) e hostname opcional.
- As regras de segurança do NFS ficam numa security list ou num NSG.
- Os comandos de montagem estão no export: Mount commands.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os dois tipos de file system que podem ser criados?
2. O que fazem os resource locks "delete" e "full", e em quais recursos eles existem?
3. Um file system pode ter mais de um export path?
4. O que as secure export options exigem do cliente?
5. Que informações do mount target são usadas no comando de montagem?
6. Onde ficam os comandos de montagem no console?
## Referências
- Documentação oficial da OCI: link da página relacionada
