> Post Office Protocol – Version 3 (POP3)

O POP3 é um protocolo simples de acesso a mensagens que faz uso do protocolo de transporte [[TCP IP|TCP]], composto por três fases a partir do estabelecimento da conexão:
- Autorização
	- Fase na qual o usuário provê um username e password para fazer o download das mensagens
- Transação
	- Fase na qual o usuário recupera as mensagens disponíveis e marca mensagens para serem apagadas
- Atualização
	- Fase na qual o usuário encerra a sessão e o servidor de mensagens efetivamente apaga as mensagens marcadas para exclusão

O protocolo POP3 possui algumas limitações, sendo elas:
- Não possui informações de estado entre sessões
	- Servidor de mensagens não sabe o que foi feito anteriormente
- Não é possível para o usuário criar pastas no servidor de e-mail e mover mensagens entre as pastas
