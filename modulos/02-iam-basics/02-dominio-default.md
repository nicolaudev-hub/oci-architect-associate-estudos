# Módulo 02 · Aula 2 — Domínio Default

> 📅 Data: 2026-12-06 · ⏱️ Duração: 4 min

## Resumo em 3 linhas
O default Domain é o dominio padrão que nasce com a tenancy e vem com um usuario admin padrão, por medida de segurança a OCI trava alguns pontos paar evitar que conta acaba quebrando por decisões erradas, a aula tamebm cita boas praticas referentes ao uso do admin user.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| Domínio Default | Nasce juntamenete com a tenancy e já possui um admin user desde o primeiro momento|
| Grupo Administrators | Assim que uma tenancy é criada, ela já possui um user admin, que controla e tem acesso a todos os recursos da tenancy. Esse grupo não pode ser excluído e precisa ter sempre no mínimo um usuário. |
| Grupo All Domain Users | Grupo onde todos os usuarios participantes do dominio participam, como se fossem um grupo de avisos para todos os funcionarios de uma empresa |
| Política do Administrators | Liberam acesso a todos os recursos a quem participa do grupo|
| Administração delegada | seria dividir a administração com os demais admins da tenancy. Ex: um admin cuida da segurança, o outro administra o dominio |

## Regras fixas do domínio Default
| Regra | Por quê |
|---|---|
| Não pode ser excluído nem desativado | ele foi criado com a tenancy estão se fosse excluido ou desativado, não seria possivel acessar a tenancy|
| Não pode ser escondido da página de login | Porque ele é o dominio base da tenancy |
| É replicado em todas as regiões | Os usuarios precisam se autenticar em todas as regiões que uma tenancy está inscrita|
## Boas práticas do administrador
**Fazer:**
- Configurar de forma segura a tenancy e criar os demais usuarios admins 
- Fazer administraçao delegada: distribuir os papeis administrativos dentro da tenancy
- Ativar e configurar a MFA
- Criar perfis de autocadastro e cuidar das aprovações

**Evitar:**
- Adicionar mais usuarios ao grupo administrators
- Usar a conta admin para tarefas do dia a dia
- Deixar todos os usuarios e grupos no dominio default e todos os recursos no comparyimento raiz

## Na prática
<!-- O que isso muda na minha tenancy? -->
- Utilizar as boas praticas de segurança 
- Atiavr e configurar o MFA
- Criar usuario para o dia a dia e deixar o admin só para ocasiões realmente necessarias

## Pontos de atenção
- ⚠️ Pontos de atenção 

- Domínio Default: não pode ser excluído, desativado nem escondido do login.
- Grupo Administrators: não pode ser excluído e precisa de no mínimo 1 membro.
- Política do Administrators: dá acesso total e não pode ser editada nem excluída.
- Papel administrativo ≠ grupo Administrators: delegar um papel (como administrador de segurança) dá poderes específicos. Colocar no grupo Administrators libera tudo.

## Perguntas para revisão
❓ Perguntas de revisão
1. Por que a OCI não deixa excluir o domínio Default nem o grupo Administrators?
2. O que acontece se você adicionar um colega ao grupo Administrators? Qual seria a alternativa mais segura?
3. Qual é a diferença entre delegar um papel administrativo e adicionar alguém ao grupo Administrators?
4. Por que não se deve usar a conta de administrador para tarefas do dia a dia?
5. Na sua própria tenancy, quais são as duas primeiras mudanças que você faria depois desta aula?

##