# Módulo 02 · Aula 5 — Managing users (+ demo)

> 📅 Data:  2026-12-05 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
 A aula cobre o ciclo de vida do usuario, quem gerencia os usuarios, as formas de criação e sincronização de usuarios ao OCI-IAM  
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Ciclo de vida (user lifecycle)

Inexistente ──criar──▶ Ativado ◀──reativar── Desativado
(non-existent)        (activated) ──desativar──▶ (deactivated)
                           │
                        excluir
                           ▼
                       Excluído (deleted)
Estágio	O que significa
Non-existent	O perfil ainda não foi criado
Activated	Acessa recursos e apps conforme suas permissões. Dá para trocar grupos (mudou de função) ou dar e remover admin roles
Deactivated	Não loga nem usa recursos, mas a conta existe e pode ser reativada. Serve para licença, bloqueio temporário ou contratado que só começa daqui a alguns dias
Deleted	Saiu da empresa. Conta excluída, e grupos, apps e admin roles revogados junto

2. Quem pode gerenciar usuários

Quem	Alcance
Tenancy admin	Tudo na tenancy, inclusive identidade
Domain admin	Tudo dentro daquele domínio
Usuário com admin role (ex.: User Manager)	Usuários e grupos do domínio
Usuário com permissão por policy	Ex.: Allow group <nome> to manage users in tenancy

3. Formas de trazer usuários (onboarding)

Situação	Método
Poucos usuários	Console ou API
Muitos de uma vez	Importação por CSV
Consumidores se cadastram sozinhos	Self-registration
Apps Oracle (HCM, OUD, OID)	App Catalog
Integração padronizada entre sistemas	SCIM APIs
AD / diretório on-premises	AD Bridge e Provisioning Bridge
Usuários vindos de federação	Just-In-Time (JIT) provisioning |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->
Demo: criar usuário e colocar no grupo

Users → Create → first name, username (netadmin01) e e-mail. Username e e-mail são campos separados, o que permite vários usuários com o mesmo e-mail.
Duas formas de colocar no grupo: pelo usuário (marcando o grupo na criação) ou pelo grupo (aba Users → Assign user to group).
Entrar no grupo não dá permissão nenhuma sozinho: falta a policy.
## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Smart NX: criar conta para quem chega e desligar quem sai. Bloquear login x excluir no Entra ID. Entra Connect ≈ AD Bridge.
Lab: o usuário não-admin do dia a dia segue esse fluxo: usuário → grupo → policy.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Desativado ≠ excluído.
Na exclusão, os vínculos são revogados automaticamente.
Admin roles delegam sem dar poder total (menor privilégio).
Associe: muitos usuários → CSV, AD on-prem → AD Bridge, federação → JIT, padrão entre sistemas → SCIM.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Diferença entre desativar e excluir? Um caso de uso para cada.
Funcionário começa em 15 dias: como deixar a conta pronta sem liberar o acesso antes?
Cite três perfis que podem criar usuários.
500 usuários num AD on-premises: qual componente usar?
O que é JIT provisioning e quando é usado?
## Referências
- Documentação oficial da OCI: link da página relacionada