# Módulo 09 · Aula 03 — Load Balancer - Parte 2

> 📅 Data: 2024-12-24 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A parte 2 completa os 9 conceitos do Load Balancer: como ele escolhe o backend (políticas de balanceamento), quanto de banda ele tem (shape flexível), como lida com criptografia (3 modos de SSL), como mantém um cliente sempre no mesmo servidor (persistência de sessão) e quais certificados usa. No fim, aparecem dois recursos de camada 7: roteamento por caminho (path) e por host.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **5. Políticas de balanceamento**

| Política | Como distribui |
|---|---|
| Round robin (padrão) | Um servidor de cada vez, em sequência |
| Least connection | Para o servidor com menos conexões ativas no momento |
| IP hash | Usa o IP de origem como chave: o mesmo IP vai sempre para o mesmo servidor (no tráfego não-sticky) |

A política se aplica de forma diferente para LBs TCP, para sessões sticky e para HTTP sticky ou não-sticky.

**6. Shape flexível**
- Você define um mínimo e um máximo de banda, entre 10 Mbps e 8.000 Mbps
- Mínimo → garante capacidade pronta na hora (prontidão imediata)
- Máximo → controla o custo
- Ex.: mínimo 10 Mbps, máximo 3.000 Mbps

**7. SSL: os três modos**

| Modo | Cliente → LB | LB → backend |
|---|---|---|
| SSL termination | 🔒 Criptografado | 🔓 Sem criptografia (o LB descriptografa e repassa) |
| Point-to-point (end-to-end) | 🔒 Criptografado | 🔒 Criptografado (o LB termina e abre uma nova conexão SSL até o backend) |
| SSL tunneling | 🔒 O LB não descriptografa: repassa o SSL direto ao backend |

**8. Persistência de sessão (sticky sessions)**
- Todas as requisições de um cliente vão para o mesmo backend
- Casos de uso: carrinho de compras, sessões de login
- Duas formas: application cookie stickiness ou load balancer cookie stickiness

**9. Certificados**
- Listener HTTPS → é preciso associar um certificado SSL de servidor ao LB
- É com ele que o LB termina a conexão e descriptografa a requisição

**Roteamento de camada 7 (via routing policies)**

| Tipo | Decide pelo... | Exemplo |
|---|---|---|
| Path-based | Caminho da URL | abc.com/app → pool 1 · /videos → pool 2 · /images → pool 3 |
| Host-based | Nome do host | abc.example.com → pool 1 · xyz.example.com → pool 2 |
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
 🔗 Conexão com o lab
O Caddy que você vai usar no GPS faz várias dessas coisas sozinho, e entender os conceitos aqui ajuda a configurá-lo:
- SSL termination: o Caddy obtém o certificado (Let's Encrypt) automaticamente, recebe o HTTPS e repassa para o backend Java em HTTP, dentro da própria VM
- Path-based routing: dá para mandar /api para o backend Java e /route para o OSRM, cada um num destino diferente, tudo atrás do mesmo domínio

Numa entrevista: "SSL termination é seguro?" → depende de onde o trecho sem criptografia passa. Se o LB e o backend estão na mesma rede privada e protegida, é comum. Se o tráfego atravessa redes não confiáveis, ou se há exigência de compliance, use point-to-point.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Round robin é a política padrão.
- Least connection = o servidor menos ocupado. IP hash = o mesmo IP vai sempre para o mesmo servidor.
- Shape flexível: de 10 a 8.000 Mbps. O mínimo garante prontidão, o máximo controla o custo.
- SSL termination = o trecho LB → backend fica sem criptografia. Point-to-point = criptografado nos dois trechos. Tunneling = o LB nem descriptografa.
- Listener HTTPS exige certificado no LB.
- Sticky session = o mesmo cliente vai sempre para o mesmo backend (carrinho, login).
- Path-based = pela URL. Host-based = pelo nome do domínio.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Quais são as três políticas de balanceamento? Qual é a padrão?
2. No shape flexível, para que serve o valor mínimo? E o máximo? Qual é a faixa permitida?
3. Compare SSL termination, point-to-point e SSL tunneling quanto à criptografia em cada trecho.
4. O que é persistência de sessão? Cite um caso de uso.
5. Qual é a diferença entre roteamento por caminho (path-based) e por host (host-based)?
## Referências
- Documentação oficial da OCI: link da página relacionada
