# Módulo 17 · Aula 13 — Securing Object Storage

> 📅 Data: 2026-12-30 · ⏱️ Duração: 3 min

## Resumo em 3 linhas
A aula junta, num checklist de segurança, tudo o que protege o Object Storage. Na configuração inicial: IAM com menor privilégio, restrição por IP (network sources), chaves próprias no Vault, TLS e security zones. Na rotina: rotação de chaves, auditoria, versionamento, permissão de apagar só para poucas pessoas, verificação de integridade com MD5 e retention rules.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Tarefas iniciais**

| Tarefa | Como |
|---|---|
| Controlar o acesso | IAM policies para usuários e recursos |
| Restringir por origem | Network sources: só aceitar requisições vindas de IPs permitidos |
| Evitar exclusões | Prevenir a exclusão de buckets e objetos (policies, versionamento, retention) |
| Criptografia | A OCI gera chaves padrão, mas a recomendação é criar e gerenciar as suas próprias chaves no Vault |
| Rede | Os dados em trânsito entre os clientes e os endpoints públicos do Object Storage usam TLS 1.2 por padrão |
| Compliance | Security zones garantem que os recursos sigam as boas práticas de segurança |

**Tarefas de rotina**

| Tarefa | Detalhe |
|---|---|
| Rotacionar as chaves | Cada master encryption key tem uma versão. Rotacionar gera uma nova versão no Vault, o que limita o volume de dados protegido por uma mesma versão e reduz o risco se uma chave vazar |
| Auditar | O Audit service registra automaticamente todas as chamadas de API aos recursos da OCI |
| Minimizar perdas | Versionamento, contra exclusões acidentais por usuários autorizados ou maliciosas |
| Menor privilégio para apagar | BUCKET_DELETE e OBJECT_DELETE só para o menor grupo possível de usuários |
| Integridade | Conferir se o MD5 calculado localmente bate com o MD5 devolvido pelo console ou pela API depois do upload |
| Imutabilidade | Retention rules |  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Dá para transformar a aula num checklist real para o bucket de backup do lab. As permissões de apagar podem ser retiradas com uma condição na policy. Na forma, algo como:

    Allow dynamic-group <vms-backup> to manage objects in compartment <lab>
      where request.permission != 'OBJECT_DELETE'

Assim, a própria VM consegue enviar backups, mas não consegue apagá-los. Se alguém invadir a VM, também não consegue. Quem apaga os backups antigos é a lifecycle policy (o serviço Object Storage), não a VM. Isso é menor privilégio na prática, e é um ótimo exemplo para contar numa entrevista.

O Audit service também já está funcionando na sua conta, de graça: Observability & Management → Audit. Vale dar uma olhada para ver as suas próprias ações registradas.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Network sources = restringir o acesso por IP de origem.
- A recomendação é usar chaves próprias no Vault (customer-managed keys).
- Os dados em trânsito usam TLS 1.2 por padrão.
- Security zones = recursos dentro das boas práticas (ex.: buckets privados).
- Rotacionar uma chave = nova versão da chave no Vault.
- O Audit service registra todas as chamadas de API automaticamente.
- BUCKET_DELETE e OBJECT_DELETE só para poucos.
- MD5 para verificar a integridade dos objetos.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Como restringir o acesso a um bucket só para requisições vindas de certos IPs?
2. Qual é a recomendação da OCI sobre as chaves de criptografia?
3. Que versão do TLS protege os dados em trânsito por padrão?
4. O que acontece quando você rotaciona uma chave no Vault, e por que fazer isso?
5. Que serviço registra todas as chamadas de API na OCI?
6. Quais permissões devem ficar com o menor número possível de usuários?
7. Como verificar a integridade de um objeto depois do upload?
## Referências
- Documentação oficial da OCI: link da página relacionada
