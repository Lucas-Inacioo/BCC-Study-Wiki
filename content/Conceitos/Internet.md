> Rede mundial de computadores.

## Periferia da Rede
### Sistemas Finais
* Computadores conectados à rede.
	* Computadores englobam: desktops, notebooks, tablets, smartphones, servidores, etc
	* Também chamados de hospedeiros ([[Hosts]]), pois hospedam aplicações que fazem uso da rede.
	* Podem ser divididos em clientes e servidores.
* Aplicações executadas pelos sistemas finais utilizam os serviços providos pelos [[Protocolos de Comunicação]], principalmente [[TCP IP]] e [[UDP]].
## Núcleo da Rede
* Emaranhado de roteadores interconectados
* Como transferir dados pela rede?
	* Duas opções:
		* [[Comutação de circuitos]]
		* [[Comutação de pacotes]]
	* A [[Comutação de pacotes]] permite a utilização da rede por um número maior de usuários.

#### Comutação de circuitos X Comutação de Pacotes
* Considerando uma rede de 1Mbps, 10kbps de consumo quando usuário ativo, usuários 10% do tempo ativos:
	* Comutação de circuitos: 10 usuários
	* Comutação de pacotes:
		* Caso tenhamos 35 usuários -> Probabilidade de 10+ usuários ativos < 0.004
		* 10 ou menos usuários, transmissão sem filas
		* 10+ usuários, fila

## Redes de acesso
> Enlace físico que conecta um sistema final a um roteador de borda

* Primeiro roteador do caminho entre um sistema final e qualquer outro sistema final remoto
* Diferentes classificações
	* Residenciais
	* Institucionais/coorporativas
	* Móveis
* Diferentes tecnologias
	* Dial-up (acesso discado)
		* Predominante nos anos 90
		* Velocidades até 56Kbps direto com roteador
		* Não é possível navegar e telefonar ao mesmo tempo
		* Utiliza a mesma frequência para internet e telefone
	* DSL (Linha Digital do Assinante):
		* Velocidades de download e upload diferentes (acesso assimétrico)
		* Utiliza frequências diferentes para download, upload e telefone
	* Hybrid fiber coaxial cable (internet à cabo)
		* Infraestrutura da TV a cabo
		* Acesso compartilhado entre residências
		* Problemas:
			* Congestionamento
			* Dimensionamento
	* Fiber-To-The-Home (fibra ótica)
		* Combinação de fibras óticas dedicadas e compartilhadas na infraestrutura
		* Redes óticas ativas (AONs) versus Redes óticas passivas (PONs)
			* Ativas: utilização de energia elétrica
			* Passivas: utilização de somente fenômenos ópticos
	* Ethernet
		* Redes locais (LAN) de empresas ou universidades fazem a conexão entre um sistema final e um roteador de borda
	* WiFi
		* Rede de acesso sem fio
		* Conecta sistemas finais à Internet via uma estação base localizada até poucas dezenas de metros de distância
	* Acesso sem fio a longa distância
		* Rede de acesso sem fio
		* Conecta sistemas finais à internet via uma estação base localizada até alguns quilômetros de distância
		* 2G e 3G
	* 4G/5G:
		* Conecta sistemas finais à internet via uma estação base localizada até alguns quilômetros de distância

#### Meio Físico
##### Meios guiados
* Propagação em meios sólidos
	* Fibra ótica
	* Fio de cobre
	* Cabo coaxial
##### Meios não guiados
* Propagação livre
	* Ondas de rádio
	* Canal de satélite

## Backbones
> Internet é uma rede de redes com hierarquia de provedores
#### ISPs Tier-1
* No centro desta hierarquia estão os provedores globais (backbones)
* Também chamados provedores de nível 1 (ISPs Tier-1)
	* Abrangência internacional/intercontinental
	* Conectam-se diretamente uns com os outros por pontos de emparelhamento
	* Também podem estar associados a pontos de troca da Internet (Internet Exchange Points - IXP)
![[Pasted image 20251001033607.png|Diagrama ISPs tier-1]]
#### ISPs Tier-2 e Tier-3
* Provedores intermediários (regionais)
* Clientes dos provedores globais
* Conectados a pelo menos um provedor global por meio de pontos de presença (Points of Presence – PoP)
* Podem conectar-se a outros provedores por meio de pontos de troca da Internet
![[Pasted image 20251001033911.png|Adição do ISP tier-2 ao diagrama]]
* Na borda da hierarquia estão os provedores de nível 3 (clientes de provedores da camada 2)
* Também estão os provedores ISP de acesso
* Representam os pontos de acesso mais próximos aos sistemas finais
![[Pasted image 20251001034020.png|Diagrama completo]]
![[Pasted image 20251001034103.png|Demonstração de conectividade na Internet]]
## Perda de pacotes
* Pacotes para serem transmitidos são enfileirados temporariamente nos buffers dos roteadores
* Buffer vazio: pacote transmitido
* Buffer não-vazio/não-cheio: pacote espera vez
* Buffer cheio: pacote descartado
## Atrasos
##### Atraso de processamento
> Inclui o tempo para determinar qual o enlace de saída do pacote e checagem de erros
##### Atraso de fila
> Tempo que um pacote tem de esperar até ser transmitido pela rede
* Depende do nível de congestionamento do roteador
##### Atraso de transmissão
> Tempo que um pacote leva para que seus bits sejam transmitidos pela rede
* Depende da capacidade de transmissão e tamanho do pacote
* Tempo = Tamanho pacote/Largura de banda
##### Atraso de propagação
> Tempo necessário para que um pacote seja enviado através do enlace (origem até destino)
* Tempo = Tamanho do enlace/Vel. de propagação
#### Atraso de nó
> Soma dos atrasos de processamento, fila, transmissão e propagação
* ANó = AP + AF + AT +AProp
## Vazão
> Para definir vazão, considere a transferência de um arquivo grande do hospedeiro A para o hospedeiro B por uma rede de computadores
##### Vazão instantânea
> Taxa (em bits/s) em que o hospedeiro B está recebendo o arquivo
##### Vazão média
> Se o arquivo consistir em F bits e a transferência levar T segundos para o hospedeiro B receber todos os F bits, então a vazão média da transferência do arquivo é F/T bits/s
##### Enlace de gargalo
> Enlace com menor capacidade de transmissão
* Determina a vazão entre servidor e cliente
* Para uma rede com N enlaces, com taxas de transmissão R1, R2, R3, ...., RN
	* Vazão é o min{R1, R2, R3,..., RN}
![[Pasted image 20251001035113.png|Exemplo de rede]]
## Estruturação
> Redes são sistemas complexos, uso de camadas hierárquicas para dividir e tratar a complexidade
#### Camadas de protocolos
* Uma camada faz uso dos serviços providos pela camada inferior para prover um ou mais serviços para a camada superior
	* Camada superior é isolada da implementação
* Modularização
	* Facilita manutenção e atualização
	* Mudanças na implementação de um serviço em uma camada é transparente para as demais
* A n-ésima camada de uma máquina se comunica com a mesma camada de outra
	* Essa comunicação é mediada por conjunto de regras e convenções, chamada de protocolo da camada n
	* Entre duas camadas, existe uma interface
		* Interface define as operações que devem ser utilizadas pela camada superior para invocar os serviços da inferior
* Conjunto de camadas e protocolos é chamado de arquitetura de rede
	* Lista de protocolos usados por um determinado sistema, um protocolo por camada, é chamado de pilha de protocolos
* Unidades de informação trocadas entre as entidades que implementam um protocolo são chamadas de Protocol Data Units (PDUs)
	* Contém um cabeçalho com informações de controle, além de possivelmente dados

![[Pasted image 20251003204630.png|Diagrama protocolos de comunicação]]
#### Serviços
> Descrição integrada de um conjunto de funcionalidades relacionadas que uma camada oferece para seus usuários

* Descrito em termos das primitivas (operações) que uma camada oferece para seus usuários e o relacionamento entre estas primitivas
	* Não inclui nenhuma informação sobre implementação
	* Disponibilizado por meio de interfaces estabelecidas entre duas camadas adjacentes
		* Camada inferior: provedor
		* Camada superior: usuário
#### Modelos de comunicação
* [[OSI]]
* [[TCP IP]]