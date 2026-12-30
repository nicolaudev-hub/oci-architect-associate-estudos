# Módulo 21 · Aula 08 — Demo: configurar a criptografia em trânsito

> 📅 Data: 2026-12-30 · ⏱️ Duração: 7 min

## Resumo em 3 linhas
A demo ativa a criptografia em trânsito em três passos: liberar a porta TCP 2051 na security list (ingress e egress), instalar o pacote oci-fss-utils na instância (que fica no repositório ol9_developer, desativado por padrão) e montar o file system com as opções de criptografia. No fim, confirma com o comando ss que a conexão está passando pela porta 2051.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Liberar a porta 2051:** File system → Exports → Mount target → subnet → Security → security list nfs-rules (a mesma da 20.4)

| Regra | Origem/destino | Protocolo | Porta |
|---|---|---|---|
| Ingress | 10.0.2.0/24 (a própria subnet) | TCP | 2051 |
| Egress | 10.0.2.0/24 | TCP | 2051 (destino) |

- Se for usar só o acesso criptografado, dá para remover as regras do NFS comum e deixar apenas a da 2051

**2. Instalar o pacote** (na instância Oracle Linux 9)

    sudo dnf repolist --all                          # o ol9_developer aparece desativado
    sudo dnf config-manager --enable ol9_developer   # ativar o repositório
    sudo dnf install oci-fss-utils

**3. Montar com a criptografia em trânsito**
- Usar o comando de montagem do console, adicionando as opções de criptografia em trânsito depois do mount (na forma, algo como):

    sudo mount -t oci-fss <IP-do-mount-target>:/<export-path> /mnt/<ponto>

**4. Conferir**

    sudo ss -nlpta | grep 2051

- Aparece a conexão estabelecida pela porta 2051 ✅

**As opções do ss**

| Opção | Significado |
|---|---|
| -n | Mostra números (portas e IPs) em vez de nomes |
| -l | Inclui as portas em escuta (listening) |
| -p | Mostra o processo dono da conexão |
| -t | Só TCP |
| -a | Todas as conexões |   |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O ss -nlpta que a demo usou é uma ferramenta de troubleshooting de rede que vale ter na ponta da língua, no estágio e em entrevistas. Ela responde perguntas como "que porta este serviço está escutando?" ou "a conexão está mesmo saindo pela porta certa?". É o substituto moderno do netstat, que está obsoleto em muitas distribuições.

E repare que a demo provou que a criptografia estava funcionando, em vez de só confiar no comando de montagem. É um bom hábito: depois de configurar algo de segurança, sempre verifique de forma independente se está ativo.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Três passos: porta TCP 2051 → pacote oci-fss-utils → montar com as opções de criptografia.
- A regra da 2051 vai na security list ou no NSG da subnet do mount target.
- Só acesso criptografado: basta a regra da 2051, sem as portas do NFS comum.
- No Oracle Linux 9, o pacote fica no repositório ol9_developer, que precisa ser ativado.
- Para conferir: ss mostrando a conexão na porta 2051.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são os três passos para ativar a criptografia em trânsito no File Storage?
2. Que regras foram criadas na security list, e por que ingress e egress?
3. Como deixar só o acesso criptografado permitido?
4. Em que repositório está o pacote oci-fss-utils no Oracle Linux 9?
5. Como a demo confirmou que a conexão estava criptografada?
6. O que significam as opções do comando ss -nlpta?
## Referências
- Documentação oficial da OCI: link da página relacionada
