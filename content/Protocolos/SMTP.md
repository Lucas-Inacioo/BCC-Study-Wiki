> Protocolo utilizado para o envio das mensagens num contexto de [[Correio eletrônico]]

Baseado na [[Modelo Cliente-Servidor|arquitetura cliente-servidor]], na qual o servidor que faz o envio de uma mensagem tem o papel de cliente e o servidor que recebe uma mensagem tem o papel servidor. Essa comunicação utiliza-se do [[TCP IP|TCP]] para transferir, de forma confiável, mensagens do cliente para o servidor no formato ASCII.

O protocolo SMTP se baseia na transferência direta entre servidores de mensagens, sem a utilização de intermediários e, quando o servidor receptor não está disponível, o servidor de origem tenta transmitir a mensagem periodicamente.

Para transmissão, são feitas 4 etapas:
- Estabelecimento da conexão
- Apresentação mútua (handshaking)
	- Troca de informações sobre os endereços de e-mail do emissor e do receptor da mensagem
- Transferência da mensagens
- Encerramento da conexão
## Exemplo
Suponha dois comunicadores, <span style="color:#ff0000">comunicador 1</span> e <span style="color:#00b0f0">comunicador 2</span>.

- <span style="color:#ff0000">Comunicador 1</span> usa cliente de e-mail para escrever uma mensagem ao <span style="color:#00b0f0">comunicador 2</span>
- Cliente de e-mail do <span style="color:#ff0000">comunicador 1</span> envia essa mensagem para o servidor de mensagens de origem, colocando-a na fila para transmissão
- Servidor de origem estabelece conexão [[TCP IP|TCP]] com o servidor de destino
- Servidor de origem transmite a mensagem ao servidor de destino
- Servidor de destino armazena a mensagem do <span style="color:#00b0f0">comunicador 2</span> na caixa postal
- <span style="color:#00b0f0">Comunicador 2</span> lê sua mensagem pelo seu cliente de e-mail
![[Pasted image 20251011220422.png|Demonstranção do exemplo acima]]
## SMTP X [[HTTP]]
Tanto o [[HTTP]] quanto o SMTP utilizam o [[TCP IP|TCP]] para a transferências das mensagens, utilizando-se de conexões persistentes. Porém, no [[HTTP]], de maneira geral, a direcionalidade das mensagens parte do servidor para o cliente, enquanto no SMTP, há uma unilateralidade, com as mensagens sempre partindo do cliente para o servidor. Essas direções recebem o nome de "pull", no [[HTTP]], E "push" no SMTP.

Quanto ao formato dos objetos transmitidos, no SMTP teremos o cabeçalho e corpo das mensagens no formato ASCII, enquanto no [[HTTP]] temos duas opções:
- HTTP/1.1 com cabeçalho ASCII e mensagens em qualquer formato
- HTTP/2 com cabeçalho binário e mensagens em qualquer formato

Por fim, quanto à transferência de múltiplos objetos, o [[HTTP]] provê mensagens de resposta separadas para cada objeto, enquanto no SMTP todos os objetos são enviados em uma mesma mensagem.
## Formato das mensagens
O formato das mensagens transmitidas no SMTP é padronizado e composto de duas partes: cabeçalho e corpo.
![[Pasted image 20251011222919.png|Estrutura das mensagens SMTP]]
Alguns dados que podem ser passados no cabeçalho são:
- To
- Cc
- Cco
- From
- Sender
- Date
- Subject
### MIME
> Multimedia mail extension

Permite a inclusão de objetos que não são texto (ASCII) nas mensagens por meio de cabeçalhos adicionais, com dois cabeçalhos principais:
- Tipo do conteúdo
- Tipo da codificação do conteúdo

Dentre os tipos e subtipos MIME, estão:
- Texto
	- Plain, HTML
- Imagem
	- JPEG, GIF
- Vídeo
	- mpeg, quicktime
- Aplicação
	- msword, octet-stream

![[Pasted image 20251011223327.png|Cabeçalho acrescido de MIME]]
## Protocolos de acesso a mensagens
Transferência de mensagens do cliente de email para o servidor origem e do servidor origem para o servidor destino utilizam o SMTP.

Por outro lado, protocolos de acesso a mensagens são utilizados para buscar a mensagem no servidor, estes protocolos são:
- [[POP]]
- [[IMAP]]
- [[HTTP#HTTP e correio eletrônico|HTTP]] 

![[Pasted image 20251011232251.png|Visualização protocolos de acesso]]