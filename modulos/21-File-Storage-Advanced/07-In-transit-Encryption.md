# Módulo 21 · Aula 07 — Criptografia em trânsito

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
A criptografia em trânsito protege, com TLS, os dados que viajam entre a instância e o file system montado. Ela exige a porta TCP 2051 liberada e o pacote oci-fss-utils na instância. Esse pacote cria um "atalho" local: o cliente NFS conversa com um endpoint NFS dentro da própria VM, e um processo em segundo plano (o forwarder) criptografa tudo e envia ao mount target por um túnel TLS.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **O que é**
- Protege os dados entre as instâncias e os file systems montados, com TLS
- Segurança de ponta a ponta

**Pré-requisito de rede**
- Liberar a porta TCP 2051 (exigida para o acesso criptografado)
- Para obrigar só o acesso criptografado: desativar as portas de acesso padrão do NFS

**Como funciona**

    Cliente NFS (na VM)
          ↓  (NFS comum, só dentro da VM)
    Endpoint NFS local (criado pelo oci-fss-utils)
          ↓
    oci-fss-forwarder (processo em segundo plano)
          ↓  (túnel TLS, porta TCP 2051)
    Mount target → file system

- O pacote oci-fss-utils (File Storage Service Client Utility) cria:
  - um network namespace
  - uma interface de rede virtual
  - um endpoint NFS local
- O processo oci-fss-forwarder roda em segundo plano: recebe as requisições do cliente NFS, criptografa e envia ao mount target pelo túnel TLS

**Os 3 passos**
1. Baixar o pacote oci-fss-utils
2. Instalar na instância
3. Montar o file system com o comando especial de criptografia em trânsito (na forma, algo como):

    sudo mount -t oci-fss <IP-do-mount-target>:/<export-path> /mnt/<ponto>  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O NFS v3 "puro" não criptografa nada: os arquivos trafegam abertos na rede. Por isso, essa solução de "túnel" é uma ideia comum em segurança: em vez de mudar o protocolo, coloca-se um intermediário que criptografa o tráfego. É o mesmo princípio do stunnel no Linux, de um túnel SSH (ssh -L) e até do que o Tailscale faz, com o WireGuard por baixo.

E a regra "desativar as portas padrão para forçar o acesso criptografado" é menor privilégio aplicado à rede: se a porta sem criptografia nem estiver aberta, ninguém consegue montar sem TLS, nem por engano.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Criptografia em trânsito do File Storage = TLS.
- Porta TCP 2051 obrigatória.
- Para forçar só o acesso criptografado: desativar as portas padrão do NFS.
- Pacote: oci-fss-utils. Processo: oci-fss-forwarder.
- O pacote cria um network namespace, uma interface virtual e um endpoint NFS local.
- A montagem usa um comando especial.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Que tecnologia protege os dados na criptografia em trânsito do File Storage?
2. Que porta precisa ser liberada?
3. Como garantir que só o acesso criptografado seja possível?
4. Que pacote precisa ser instalado na instância, e o que ele cria?
5. O que faz o processo oci-fss-forwarder?
6. Quais são os três passos para ativar a criptografia em trânsito?
## Referências
- Documentação oficial da OCI: link da página relacionada
