> Internet Control Message Protocol
 
Protocolo de controle usado por hospedeiros e roteadores para a troca de informações sobre a rede

Camada de rede “sobre” o IP, as mensagens ICMP são carregadas por meio de datagramas IP:
- Campos de tipo e código
- Também contém o cabeçalho e os primeiros 8 bytes do datagrama IP que originou a mensagem

- Destination unreachable
	- Quando o roteador não pode localizar o destino ou quando um pacote com o bit DF não pode ser entregue porque uma rede com “pacote pequeno” encontra-se no caminho
- Time exceeded
	- Enviada quando um pacote é descartado pois o TTL alcançou o valor 0
	- Mensagem usada originariamente para a implementação do aplicativo traceroute
		- Pacote é inicialmente enviado com TTL igual a 1
		- Pacote é reenviado com TTL igual a 2
		- Roteadores enviam mensagem indicando que TTL expirou
		- Processo é repetido até que o destino seja alcançado
- Parameter problem
	- Indica que um valor ilegal foi detectado no campo de cabeçalho
- Source quench
	- Usado originariamente para restringir um host que estava enviando muitos pacotes
	- Hoje é feito controle de congestionamento via TCP
- Redirect
	- Usada quando um roteador observa que um pacote parece estar roteado incorretamente
- Echo e echo reply
	- Enviada para determinar se um destino pode ser alcançado e está atualmente ativo
	- Ao receber uma mensagem de echo, destino deve responder com uma mensagem echo reply
- Timestamp request e reply
	- Similar ao echo e echo reply
	- Tempo de chegada e saída (resposta) são registrados na mensagem
- Router advertisement e router solicitation
	- Usadas para permitir que hospedeiros encontrem roteadores vizinhos
	- Hospedeiro precisa encontrar o endereço de pelo menos um roteador na sua sub-rede para enviar pacotes pela rede local