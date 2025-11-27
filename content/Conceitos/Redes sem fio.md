Elementos
- Hospedeiros
	- Equipamentos de sistemas finais que executam aplicações
- Infraestrutura de rede
	- Rede maior com a qual um hospedeiro sem fio pode querer se comunicar
- Estação-base
	- Responsável pelo envio e recebimento de dados de/para um hospedeiro sem fio associado
	- Hospedeiro está dentro do alcance de comunicação sem fio da estação-base
		- Hospedeiro usa a estação-base para transmitir dados entre ele e a rede maior
	- Coordena a transmissão de vários hospedeiros sem fio associados
	- Torres celulares e pontos de acesso
	- Quando hospedeiros estão associados com uma estação-base, diz-se que estão operando em modo de infraestrutura
		- Todos os serviços tradicionais de rede (e.g., atribuição de endereços IP e roteamento) são providos pela rede a qual a estação-base está associada
	- Quando os hospedeiros sem fio não dispõe de nenhuma infraestrutura deste tipo (e.g., ausência de uma estação base) com a qual se conectar, diz-se que estão operando em modo ad hoc
	- Quando um hospedeiro móvel se desloca para fora da faixa de alcance de uma estação-base e entra na faixa de uma outra, ele muda seu ponto de conexão com a rede maior
		- Transferência (handoff)
- Enlaces sem fio
	- Hospedeiro se conecta a outros hospedeiros ou a uma estação base por meio de um enlace de comunicação sem fio
	- Diferentes tecnologias
	- ![[Pasted image 20251126202350.png|Exemplos de tecnologias de conexão]]
## Diferenças entre enlaces com e sem fio
- Redução da força do sinal
	- Radiações eletromagnéticas são atenuadas quando atravessam algum tipo de matéria
	- Sinal também se dispersa ao ar livre, à medida em que aumenta a distância entre emissor e receptor
- Interferência de outras fontes
	- Várias fontes de rádio transmitindo na mesma banda de frequência sofrerão interferência umas com as outras
	- Ruídos eletromagnéticos presentes no ambiente pode resultar em interferência
- Propagação multivias
	- Ocorre quando porções da onda eletromagnética refletem em objetos e no solo e tomam caminhos de comprimento diferentes entre um emissor e um receptor, causando embaralhamento

Em geral, enlaces sem fio resultam em uma maior taxa de erros e alguns outros problemas:
- Problema do terminal oculto
	- Obstruções físicas presentes no ambiente podem impedir que dois terminais escutem transmissões de um e de outro, mesmo que estas transmissões estejam interferindo em um mesmo destino
	- ![[Pasted image 20251126203955.png|Problema do terminal oculto]]
- Problema do desvanecimento do sinal
	- Distância física entre dois terminais grande o suficiente para que o sinal destes não seja captado, embora o sinal destes possa estar interferindo com a transmissão para um terceiro equipamento comum
	- ![[Pasted image 20251126204044.png|Problema do desvanecimento do sinal]]
## Redes Wi-Fi
- Conjunto de padrões
![[Pasted image 20251126204144.png|Padrões Wi FI]]
- Características comuns dos padrões
	- Usam o mesmo protocolo de acesso ao meio, protocolo CSMA/CA
	- Usam a mesma infraestrutura de quadros para a camada de enlace
	- Suportam compatibilidade reversa, isto é, são capazes de interagir com dispositivos que utilizam um padrão anterior
- Diferenças entre os padrões
	- Uso de duas faixas de frequência diferentes
		- 2,4 a 1,485 GHz (chamada faixa de 2,4 GHz)
		- 5,1 a 5,8 GHz (chamada faixa de 5 GHz)

- Arquitetura 802.11
	- Conjunto básico de serviço (Basic Service Set - BSS)
		- Bloco construtivo
		- Contém uma ou mais estações sem fio e uma estação-base central, conhecida como ponto de acesso (Access Point - AP)
	- Cada estação sem fio ou ponto de acesso possui um endereço MAC de 6 bytes (endereços administrados pelo IEEE)
- Conexão
	- Varredura passiva
		- Um AP envia periodicamente quadros de sinalização, cada qual incluindo o SSID e o endereço MAC do AP
		- Estação sem fio faz varredura nos 11 canais em busca de quadros de sinalização
	- Varredura ativa
		- Estação sem fio transmite um quadro de investigação recebido por todos os APs dentro de uma faixa do hospedeiro sem fio
		- Estação sem fio escolhe o AP com quadro de sinalização recebido com maior intensidade de sinal
![[Pasted image 20251126205641.png|Varredura ativa X passiva]]
- Após seleção de um AP, estação sem fio e AP dialogam usando o protocolo de associação 802.11
	- Pode exigir algum tipo de autenticação
- Necessidade de um protocolo de acesso múltiplo para coordenar a comunicação do AP com as várias estações sem fio associadas
	- Uso do protocolo CSMA com prevenção de colisão (Collision Avoidance - CA)
		- Diferente do CSMA/CD
			- Ao invés de detectar colisão, o 802.11 usa técnicas de prevenção de colisão
			- Em função das altas taxas de erro, o 802.11 usa um esquema de reconhecimento/prevenção de camada de enlace
		- Não implementa a detecção de colisão
			- Exige as capacidades de enviar (próprio sinal) e receber (sinal de outras estações) ao mesmo tempo
				- Caro implementar um hardware com essas características
			- Não há garantias de que todas as colisões serão detectadas (problema do terminal oculto)
-  Antes que uma estação comece a transmitir, esta deve aguardar um período de tempo conhecido como Espaçamento Interquadros Distribuído (Distributed InterFrame Spacing – DIFS)
	- Objetivo é “adquirir a posse” do canal verificando se nenhuma outra estação encontrase no “meio de um diálogo”
	- Quando a estação destino recebe um quadro que passou pela verificação de CRC, ela espera um período de tempo e então devolve um quadro de reconhecimento
- Depois que um quadro é enviado, é exigido um período de inatividade (para que as estações possam perceber o término de uma transmissão) antes que qualquer estação possa enviar um quadro (Short Inter-Frame Spacing - SIFS)

- Prevenção de colisão usando os quadros RTS e CTS
	- Esquema de reserva inteligente que ajuda a evitar colisões mesmo na presença de terminais ocultos
	- Quadros de controle RTS e CTS
		- RTS (Request to Send)
		- CTS (Clear to Send)
	- Quando um remetente quer enviar um quadro de dados, este primeiramente envia um quadro RTS ao AP indicando o tempo total requerido para transmitir o quadro de dados e de reconhecimento
	- Quando AP recebe o quadro RTS, responde fazendo a transmissão broadcast de um quadro CTS
		- Quadro dá ao remetente uma permissão explícita para enviar
		- Quadro instrui outras estações a não enviar durante o tempo reservado
![[Pasted image 20251126212247.png|Uso de RTS e CTS]]
- Quadro IEEE 802.11
	- Apresenta algumas semelhanças com o quadro Ethernet