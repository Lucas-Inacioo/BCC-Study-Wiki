> Internet Message Access Protocol

Protocolo de acesso a mensagens que introduz uma séria de melhorias em relação ao [[POP|POP3]], nele, o cliente IMAP estabelece conexão TCP com servidor IMAP e, então, cliente autentica-se e interage com servidor por meio de um conjunto de comandos.
## Características
- Mantém todas as mensagens no servidor de email
- Permite criar e organizar mensagens em pastas (mailbox)
	- Inbox é a pasta default para uma nova mensagem
- Permite a busca por mensagens nas pastas a partir de um certo critério
- Mantém informações de estado entre sessões
	- Nomes de pastas e mensagens em pastas
- Permite a leitura e o download dos diferentes componentes de uma mensagem separadamente
## Comandos
Alguns exemplos de comandos IMAP:
- CREATE
	- Cria uma pasta
- DELETE
	- Deleta uma pasta
- LIST
	- Lista as pastas disponíveis
- FETCH
	- Captura as mensagens de uma pasta
- SEARCH
	- Localiza mensagens em uma pasta