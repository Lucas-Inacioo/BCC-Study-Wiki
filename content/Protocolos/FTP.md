> File Transfer Protocol

O FTP é um protocolo para transferência de arquivos de e para um hospedeiro remoto, com [[Modelo Cliente-Servidor|arquitetura cliente/servidor]].

![[Pasted image 20251011204141.png|Protocolo FTP]]
## Separação das conexões
O protocolo FTP prevê a separação das conexões de controle e dados, com isso:
- Cliente FTP contata servidor FTP (porta 21)
- Cliente envia identificação do usuário e senha por meio da conexão de controle
- Cliente envia informações para a mudança no diretório remoto por meio da conexão de controle
- Quando o servidor recebe comando para a transferência de arquivo pela conexão de controle, este abre uma conexão TCP adicional para a transferência de dados (porta 20)
- Servidor transfere apenas um arquivo por meio de uma conexão de dados
- Para nova transferência, é necessária uma nova conexão de dados
![[Pasted image 20251011204528.png|Diagrama das separações]]
Essa separação das informações de controle e dados em conexões distintas é chamada "out-of-band", diferente da conexão "in-band", utilizada por protocolos como o [[SMTP]] ou [[HTTP]].
## Comandos
Para o protocolo FTP, os comandos consistem em 7 bits, no formato ASCII, portanto, são legíveis para as pessoas. Os comandos consistem de <span style="color:#00b0f0">quatro caracteres ASCII maiúsculos</span>, com alguns <span style="color:#00b050">argumentos opcionais</span>.

Alguns exemplos de comandos são:

- <span style="color:#00b0f0">USER</span> <span style="color:#00b050">username</span>
	- Envio da identificação do usuário para o servidor
- <span style="color:#00b0f0">PASS</span> <span style="color:#00b050">password</span>
	- Envio da senha do usuário para o servidor
- <span style="color:#00b0f0">LIST</span>
	- Requisita o envio de uma lista de todos os arquivos do diretório remoto atual
- <span style="color:#00b0f0">RETR</span> <span style="color:#00b050">filename</span>
	- Requisita o envio de um arquivo do diretório remoto atual para o diretório local atual
- <span style="color:#00b0f0">STOR</span> <span style="color:#00b050">filename</span>
	- Requisita a transferência de um arquivo do diretório local atual para o diretório remoto atual

Respostas aos comandos também são enviadas no formato ASCII, com estruturas similares às respostas do HTTP, por exemplo:
- 331 Username OK, password required
- 125 Data connection already open; transfer starting
- 452 Error writing file