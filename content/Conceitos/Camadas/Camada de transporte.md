#### Serviços de rede
O protocolo de rede (IP) se baseia no [[Modelo de serviço do melhor esforço]].
## Serviços e protocolos de transporte
> Proveem comunicação lógica entre processos executando em diferentes máquinas

Causam a percepção de que as máquinas estão diretamente conectadas e são executados somente em máquinas finais:
- Emissor: quebra mensagens em segmentos e os repassa para a camada de rede
- Receptor: remonta os segmentos em mensagens e os repassa para a camada de aplicação

### Camada de rede x Camada de transporte
- Camada de rede
	- Comunicação lógica entre máquinas
- Camada de transporte
	- Comunicação lógica entre processos
	- Depende dos serviços da camada de rede
![[Pasted image 20251012040209.png|Diagrama camada de transporte]]
### Serviços
- *Veja [[TCP IP|TCP]]*
	- Entrega confiável e em ordem de segmentos
	- Controle de congestionamento
	- Controle de fluxo
	- Estabelecimento de conexão
- *Veja [[UDP]]*
	- Entrega não confiável e (possivelmente) fora da ordem de segmentos
	- Extensão básica dos serviços providos pelo [[TCP IP|IP]]
- Serviços não disponíveis
	- Garantia de atraso
	- Garantia de largura de banda
## Multiplexação e Demultiplexação
### Multiplexação
- Ocorre no emissor
- Recolhimento dos dados recebidos de diferentes sockets e a adição de um cabeçalho apropriado a esse dados
### Demultiplexação
- Ocorre no receptor
- Entrega dos segmentos recebidos para o socket correspondente
------
O hospedeiro recebe um datagrama IP, sendo que cada datagrama possui os endereços IP das máquinas de origem e destino. Cada datagrama carrega consigo 1 segmento da camada de transporte, que por sua vez, cada segmento da camada de transporte possui os números das portas de origem e destino.

Então, o hospedeiro utiliza os endereços IP e número das portas para direcionar o segmento para o socket correspondente.

![[Pasted image 20251012042943.png|Formato do segmento]]
### Multiplexação e Demultiplexação no UDP
- Socket do UDP é identificado por meio de:
	- Endereço IP da máquina destino
	- Número da porta de destino

- Um host ao receber um segmento UDP:
	- Verifica número da porta de destino
	- Direciona o segmento UDP para o socket correspondente ao número da porta

Segmentos UDP com diferentes endereços de IP de origem ou diferentes números de porta de origem são todos direcionados para um mesmo socket destino.

![[Pasted image 20251012043306.png|Diagrama UDP]]
### Multiplexação e Demultiplexação no TCP
- Socket do TCP é identificado por meio de:
	- Endereço IP da máquina origem
	- Número da porta de origem
	- Endereço IP da máquina destino
	- Número da porta de destino

Host receptor usa todos os quatro valores para direcionar um segmento recebido para o socket apropriado e o host pode suportar várias conexões simultaneamente em uma mesma porta.

![[Pasted image 20251012043455.png|Diagrama TCP]]