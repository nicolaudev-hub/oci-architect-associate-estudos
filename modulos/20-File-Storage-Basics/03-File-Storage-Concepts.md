# Módulo 20 · Aula 03 — Conceitos do File Storage

> 📅 Data: 2026-12-30 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O File Storage tem três peças. O file system é onde os arquivos ficam. O mount target é o endpoint NFS dentro de uma subnet, com o IP ou o nome DNS que os clientes usam para montar. O export é a camada de controle que liga os dois e define quem pode acessar e como. Um mesmo mount target pode servir vários file systems, cada um com um export path diferente.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **As 3 peças**

| Peça | O que é | Analogia |
|---|---|---|
| File system | O armazenamento onde os arquivos ficam | O armário com as pastas |
| Mount target | O endpoint NFS numa subnet, altamente disponível, com o IP ou o nome DNS do comando de montagem | A porta da sala onde o armário fica |
| Export | Controla como os clientes NFS acessam o file system pelo mount target | O porteiro, com a lista de quem pode entrar e o que pode fazer |

**Termos do export**

| Termo | Significado |
|---|---|
| Export set | O conjunto de exports de um mount target (cada mount target tem um) |
| Export path | O caminho que identifica unicamente um file system dentro do mount target (ex.: /fs-dados) |
| Export options | Os parâmetros de acesso dos clientes NFS. Até 100 por export |

**Regras**
- Um file system precisa de pelo menos um export num mount target para poder ser montado
- Um mount target pode servir vários file systems (um export para cada, com export paths diferentes)
- Você pode criar quantos exports quiser num mount target

**Passos para montar**
1. Liberar as portas do NFS na security list ou no NSG
2. Criar uma instância e acessá-la por SSH
3. Instalar o cliente NFS
4. Criar o diretório do ponto de montagem
5. Ver o mount target no console
6. Copiar os comandos de montagem do console e rodar no cliente

    sudo yum install nfs-utils          # Oracle Linux (no Ubuntu: sudo apt install nfs-common)
    sudo mkdir -p /mnt/meufs
    sudo mount <IP-do-mount-target>:/<export-path> /mnt/meufs
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
As portas do NFS são uma pegadinha comum. Pela documentação da OCI, a lista costuma ser TCP 111 e 2048 a 2050, e UDP 111 e 2048 (confira a lista atual na documentação antes de montar). Se o mount ficar "travado" sem resposta, quase sempre é uma porta bloqueada: na security list ou no NSG da subnet do mount target, ou da subnet da instância, ou no firewall da VM (as duas camadas de firewall do 18.10).

E repare que o mount target fica numa subnet: ele tem um IP privado da sua VCN. Isso quer dizer que, para outra VCN ou para a sua rede local acessar, valem as mesmas regras de roteamento que você estudou nos módulos 5 e 7.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Três peças: file system, mount target e export.
- Mount target = endpoint NFS numa subnet, com IP ou DNS, altamente disponível.
- Um mount target pode servir vários file systems.
- Export path = identifica o file system dentro do mount target.
- Cada mount target tem um export set (um ou mais exports).
- Até 100 export options por export.
- Um file system precisa de pelo menos um export para ser montado.
- Antes de montar: liberar as portas do NFS na security list ou no NSG.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as três peças do File Storage, e qual é o papel de cada uma?
2. O que o mount target fornece para o comando de montagem?
3. Um mesmo mount target pode servir mais de um file system? Como?
4. O que é o export path?
5. Quantas export options um export pode ter?
6. Quais são os passos para montar um file system numa instância?
## Referências
- Documentação oficial da OCI: link da página relacionada
