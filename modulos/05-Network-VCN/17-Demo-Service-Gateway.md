# Módulo 05 · Aula 17 — Demo Servica Gateway

> 📅 Data: 2026-12-20 · ⏱️ Duração: 12 min

## Resumo em 3 linhas
A demo prova com logs que o Service Gateway muda o caminho do tráfego. O mesmo upload para o Object Storage foi feito duas vezes: pelo NAT, o log registra o IP público do NAT, e pelo SGW, o log registra o IP privado da instância. Isso mostra que o tráfego não passou pela rede pública.
## Conceitos-chave
| Conceito | Explicação (com minhas palavras) |
|---|---|
|  1. Preparar o bucket

Storage → Object Storage → Create Bucket → demo-sgw
Ativar o log de escrita do bucket
Criar uma Pre-Authenticated Request (PAR): uma URL que permite gravar no bucket sem autenticação. ⚠️ Ela só aparece uma vez, então copie na hora.

2. Upload pelo NAT (o "antes")

bash
curl -X PUT --upload-file nat-upload.txt "<URL da PAR>"
-X PUT = método HTTP de envio
--upload-file = o arquivo que vai ser enviado
O comando é silencioso: se não aparecer erro, deu certo.
📋 No log, clientIpAddress = IP público do NAT Gateway

3. Criar o Service Gateway

Gateways → Create Service Gateway → demoSGW
Serviços: "All services" da região ou só "Object Storage". A demo usou só Object Storage.

4. Criar a rota

privateRT01 → Add Route Rule → Target type: Service Gateway → Destination: Object Storage (o service label) → Target: demoSGW

5. Upload pelo SGW (o "depois")

O mesmo comando e a mesma URL, só mudando o nome do arquivo para sgw-upload.txt
📋 No log, clientIpAddress = 10.0.1.121, o IP privado da instância
Confirmação na VM: ip a → mostra 10.0.1.121 ✅ |

## Como funciona
<!-- Diagrama em Mermaid, se fizer sentido. O GitHub desenha automaticamente. -->

## Na prática
<!-- Onde isso aparece no console, na CLI ou no meu lab. -->
⚠️ Cuidado com as PARs: quem tiver a URL pode gravar ou ler no bucket, sem login nenhum. Trate como senha: guarde no Bitwarden, dê data de expiração e nunca coloque no repositório público. Para o backup do lab, a escolha mais segura continua sendo o dynamic group + instance principal, sem URL secreta para vazar.
A técnica de validação (fazer a mesma operação antes e depois e comparar o IP no log) é ótima para usar no seu próprio backup, provando que ele passa pelo SGW. Isso vira print para o LinkedIn. 📸
## Pontos de atenção
<!-- Pegadinhas, limites e erros comuns. -->
Pelo NAT, o tráfego não sai da região, mas fica exposto na rede pública da OCI. Esse é o motivo para usar o SGW.
O endpoint não muda. O curl usou a mesma URL nas duas vezes, e só a rota mudou. O SGW atua no caminho, não no destino.
Duas opções de serviço no SGW: All <região> Services in Oracle Services Network ou <região> Object Storage.
Como a OCI escolheu entre NAT e SGW? Pela regra mais específica: a faixa do Object Storage é mais específica que 0.0.0.0/0.
A prova do caminho está no log: IP público = passou pelo NAT; IP privado = passou pelo SGW.
PAR (Pre-Authenticated Request): uma URL de acesso sem autenticação, exibida uma única vez.
## Perguntas para revisão
<!-- Perguntas escritas por mim para testar o entendimento. -->
Se o tráfego pelo NAT nem sai da região, por que usar um SGW?
O que apareceu no campo clientIpAddress do log em cada upload, e o que isso prova?
O que é uma Pre-Authenticated Request? Que cuidado ela exige?
A URL do upload mudou entre o teste pelo NAT e o teste pelo SGW? O que mudou, então?
Quais são as duas opções de serviço ao criar um Service Gateway?
## Referências
- Documentação oficial da OCI: link da página relacionada