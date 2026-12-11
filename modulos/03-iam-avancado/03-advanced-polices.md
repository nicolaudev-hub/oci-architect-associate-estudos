# Módulo 03 · Aula 3 — Politicas Avançadas

> 📅 Data: 2026-12-10 · ⏱️ Duração: 6 min

## Resumo em 3 linhas
Por trás de cada verb, a OCI concede um pacote de permissões (e, por trás delas, operações de API). Quando o pacote de um verb dá mais do que o necessário, você pode usar o where para liberar só as permissões específicas que a pessoa precisa. É o menor privilégio levado ao nível mais fino.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  As três camadas

Verb (o que você escreve)  →  Permissões (o pacote)  →  Operações de API (o que de fato roda)
inspect volumes            →  VOLUME_INSPECT         →  ListVolumes, GetVolume
Permissão = a unidade atômica de autorização.
São escritas em MAIÚSCULAS: VOLUME_INSPECT, VOLUME_UPDATE...

2. Os verbs vão acumulando permissões (exemplo com volumes)

Verb	Permissões que recebe
inspect	VOLUME_INSPECT
read	o mesmo do inspect (para volumes)
use	+ VOLUME_UPDATE, VOLUME_WRITE
manage	+ VOLUME_CREATE, VOLUME_DELETE, VOLUME_MOVE (tudo)

3. A técnica: verb amplo + condição que recorta

Exemplo 1, objetos: manage objects dá tudo. Restringindo a um bucket e a só criar:

Allow group Audit to manage objects in compartment Acme
  where all {target.bucket.name = 'BucketA', request.permission = 'OBJECT_CREATE'}

Repare no all (E): as duas condições precisam ser verdadeiras.

Exemplo 2, volumes: tudo menos excluir. Duas formas:

# Lista o que pode (any = OU)
Allow group XYZ to manage volumes in compartment X
  where any {request.permission = 'VOLUME_INSPECT', request.permission = 'VOLUME_UPDATE',
             request.permission = 'VOLUME_WRITE',   request.permission = 'VOLUME_CREATE',
             request.permission = 'VOLUME_MOVE'}

# Ou exclui só o que não pode
Allow group XYZ to manage volumes in compartment X
  where request.permission != 'VOLUME_DELETE'

Também dá para filtrar por operação de API com request.operation (ex.: 'ListVolumes').

Exemplo 3, só enviar e listar objetos num bucket:

Allow group Uploaders to manage objects in compartment X
  where all {target.bucket.name = 'BucketA',
             any {request.permission = 'OBJECT_CREATE', request.permission = 'OBJECT_INSPECT'}}

Exemplo 4, por horário: variáveis de tempo, por exemplo para um grupo de terceirizados só usar as instâncias em horário comercial:

Allow group Contractors to use instances in compartment X
  where request.utc-timestamp.time-of-day between '12:00:00Z' and '21:00:00Z' |

  O horário é em UTC (o Z). 09h–18h de Brasília = 12h–21h UTC

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
Conexão com o seu lab
Os backups do osrm-sudeste no Object Storage (a 3ª cópia da regra 3-2-1, que está nas pendências): o ideal é um grupo que só pode enviar (OBJECT_CREATE) e listar (OBJECT_INSPECT) naquele bucket, e não pode apagar. Se a credencial vazar, o atacante consegue enviar arquivos, mas não destrói os seus backups. É a ideia de backup imutável, que é defesa clássica contra ransomware, e ótimo papo de Blue Team em entrevista.
Para o Terraform: manage + != 'VCN_DELETE' impediria um terraform destroy acidental de apagar a rede. Mas atenção: isso também impede o Terraform de recriar recursos quando você muda algo, então só vale em produção, não no Lab.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Permissões são MAIÚSCULAS com o nome do recurso: VOLUME_DELETE, OBJECT_CREATE.
request.permission filtra por permissão; request.operation filtra por operação de API.
"Pode tudo, menos excluir" → manage + request.permission != 'X_DELETE'. Cenário clássico de prova.
Criar e excluir só vêm com manage. Por isso, para permitir criar sem excluir, você precisa partir do manage e recortar: use não serviria, porque não inclui criar.
all x any de novo: bucket E permissão → all; permissão A OU B → any. E dá para aninhar um dentro do outro.
Policies granulares demais ficam difíceis de manter. Use quando o risco justifica (exclusão de dados, acesso de terceiros).
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
O que é uma permissão na OCI, e como ela se relaciona com os verbs?
Quais permissões o verb manage adiciona em relação ao use, no caso de volumes?
Escreva uma policy em que o grupo pode fazer tudo com volumes, menos excluir.
Por que, para permitir criar sem excluir, é preciso partir do manage e não do use?
Qual é a diferença entre request.permission e request.operation?
Um grupo só pode enviar arquivos para um bucket específico. Escreva a condição (atenção ao all/any).
## Referências
- Documentação oficial da OCI: link da página relacionada