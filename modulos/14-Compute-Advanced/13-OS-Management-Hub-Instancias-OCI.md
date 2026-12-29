# Módulo 14 · Aula 13 — OS Management Hub para instâncias OCI

> 📅 Data: 2029-12-29 · ⏱️ Duração: 9 min

## Resumo em 3 linhas
Para colocar instâncias da OCI no OS Management Hub, são três etapas: garantir a rede (as instâncias precisam alcançar o serviço), configurar os software sources e os profiles (que repositórios e que configurações as instâncias vão receber) e registrar as instâncias, ativando o plugin do OS Management Hub no Oracle Cloud Agent e escolhendo um profile.

## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **Etapa 1: rede**

| Onde está a instância | O que precisa |
|---|---|
| Subnet privada | Service gateway com o rótulo "All <região> Services in Oracle Services Network", ou um NAT gateway |
| Subnet pública | Internet gateway |
| Windows | Regras na security list ou no NSG liberando as portas e os IPs dos servidores do Windows Update |

**Etapa 2: software sources** (coleções de pacotes, como repositórios)
- É o primeiro nível de controle sobre o que as instâncias podem instalar
- É preciso ter pelo menos um vendor software source antes de registrar qualquer instância
- Depois de adicionado, fica disponível em todos os compartments, regiões e management stations

| Tipo | O que é | Pode mudar? |
|---|---|---|
| Vendor | Todo o software fornecido pelo fabricante do SO. É a base de todos os outros | É o repositório oficial |
| Custom | Parte de um vendor e aplica filtros para incluir ou excluir pacotes | Sim |
| Versioned custom | Igual ao custom, mas com um número de versão | Não: o conteúdo é fixo depois de criado. Ideal para dev → teste → produção |

**Etapa 2: profiles** (templates de registro)
- Definem: software sources, lifecycle stage membership (dev, teste ou produção) e group membership
- ⚠️ Só atuam no registro. Depois que a instância é registrada, o profile não a afeta mais
- São específicos por local: um profile da OCI é para instâncias da OCI (a transcrição diz "can use", mas pela lógica de "location-specific" o certo é que não dá para usar um profile da OCI numa instância do seu datacenter; confira no slide)

**Etapa 3: registrar a instância**
1. Criar a instância com a rede certa (service gateway na subnet privada ou internet gateway na pública)
2. Oracle Cloud Agent → ativar o plugin OS Management Hub Agent
3. Escolher o profile na ativação → a instância aparece como managed instance
  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
O service gateway com "All Services" voltou! É o mesmo que você planejou para o backup no Object Storage (SGW + dynamic group). Vale fixar: o rótulo "All <região> Services" dá acesso a todos os serviços da OCI (OSMH, Object Storage etc.), enquanto o rótulo "OCI <região> Object Storage" dá acesso só ao Object Storage. Para o OSMH, precisa do "All".

E o versioned custom software source é a ideia de "congelar versões" que você vai ver em DevOps o tempo todo: o pacote que foi testado em dev é exatamente o mesmo que vai para produção. É a mesma lógica de usar uma tag fixa de imagem Docker (nginx:1.27.3) em vez de nginx:latest.

## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Subnet privada: service gateway (All Services) ou NAT. Subnet pública: internet gateway.
- É obrigatório ter pelo menos um vendor software source antes de registrar instâncias.
- 3 tipos de software source: vendor, custom (com filtros) e versioned custom (com versão, imutável).
- Versioned custom = consistência entre dev, teste e produção.
- O profile define software sources, lifecycle stage e grupo.
- O profile só vale no momento do registro.
- O registro é feito ativando o plugin do OSMH no Oracle Cloud Agent e escolhendo um profile.

## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. O que uma instância numa subnet privada precisa para falar com o OSMH? E numa subnet pública?
2. Qual software source é obrigatório antes de registrar instâncias?
3. Qual é a diferença entre um custom e um versioned custom software source?
4. Por que o versioned custom é útil em ambientes de dev, teste e produção?
5. O que um profile define? Ele continua valendo depois do registro?
6. Como se registra uma instância da OCI no OSMH?
## Referências
- Documentação oficial da OCI: link da página relacionada
