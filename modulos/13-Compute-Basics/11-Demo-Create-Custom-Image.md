# Módulo 13 · Aula 11 — Demo: criar uma Custom Image

> 📅 Data: 2026-12-29 · ⏱️ Duração: 8 min

## Resumo em 3 linhas
A demo prepara uma instância com um servidor web (Apache + PHP), cria uma custom image a partir dela e usa essa imagem para criar uma segunda instância. A nova VM já nasce com tudo configurado, sem refazer a instalação. E a página web mostra o nome e o IP da nova máquina, o que prova que a configuração foi copiada, mas cada instância tem a sua própria identidade.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
| **1. Preparar a instância original**
- Security list da subnet pública: ingress 0.0.0.0/0 → TCP 80 (HTTP)
- Na VM: instalar o Apache com PHP e criar uma página que mostra o nome da demo, o hostname e o IP da instância

**2. Criar a custom image**
- Instância → Actions → More actions → Create custom image → nome: my web server
- ⚠️ Durante a criação, a instância pode parar de responder. Espere terminar antes de acessá-la de novo
- O progresso aparece em Work requests (porcentagem e estado)

**3. Criar uma instância a partir da imagem**
- Compute → Custom images → a imagem → Create instance → nome: custom-image-instance
- Mesma VCN e mesma subnet pública
- Chave SSH: "No SSH keys", porque a chave já está dentro da imagem
- Boot volume: sem mudanças → Create

**4. Testar**
- Abrir o IP público da nova instância no navegador → a mesma página aparece ✅
- Mas com o hostname custom-image-instance e o IP privado da nova VM (10.0.2.238)  |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
🔗 Conexão com o lab
Repare no detalhe da página dinâmica: ela mostrou o hostname e o IP da nova instância, e não os da original. Isso é importante numa "golden image": tudo o que é específico de cada máquina (nome, IP, identificadores) precisa ser lido na hora, e não ficar fixo dentro da imagem. Se o IP estivesse escrito num arquivo de configuração, todas as cópias ficariam com o IP errado.

O mesmo vale para o GPS: se um dia você criar uma imagem da A1, garanta que nada no código ou nas configurações dependa do IP fixo da máquina original. Use nomes (DNS) ou leia as informações da própria instância.
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
- Caminho: Instância → More actions → Create custom image.
- A instância pode ficar sem responder durante a criação da imagem (a aula 13.3 dizia que ela desliga e reinicia).
- O progresso aparece em Work requests.
- As custom images ficam em Compute → Custom images, e é de lá que se cria uma instância a partir delas.
- A nova instância herda o conteúdo do disco (programas, configurações e até as chaves SSH), mas ganha o seu próprio hostname e IP.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
1. Onde fica a opção de criar uma custom image a partir de uma instância?
2. O que acontece com a instância original durante a criação da imagem?
3. Por que não foi preciso adicionar uma chave SSH na nova instância?
4. Por que a página da nova instância mostrou um hostname e um IP diferentes dos da original?
5. Onde você acompanha o progresso da criação da imagem?
## Referências
- Documentação oficial da OCI: link da página relacionada
