> Responsável pela transferência de um datagrama de um nó, para outro nó adjacente através de um enlace de comunicação

- Hospedeiros e roteadores são chamados de nós
- Canal de comunicação que conecta nós adjacentes ao longo do caminho de comunicação é chamado enlace
- PDU na camada de enlace é chamada quadro
	- Encapsula um datagrama

Serviços:
- Enquadramento de dados
	- Protocolos da camada de enlace encapsulam um datagrama dentro de um quadro para que este possa ser transmitido
- Acesso ao enlace
	- Protocolo MAC - Medium Access Control - define as regras por meio das quais um quadro é transmitido sobre um enlace
		- Ponto a ponto: protocolo "simples"
		- Meio compartilhado: protocolo "sofisticado"
	- Endereços físicos são utilizados nos cabeçalhos para identificar a fonte e o destino do quadro
- Entrega confiável
	- Garante que a transferência do datagrama da camada de rede será feita sem erros através do enlace
	- Normalmente não é utilizado em enlaces com baixa taxa de erros
		- Fibra ótica, enlaces coaxiais e enlaces de pares de fios trançados
		- Usado, por exemplo, em enlaces sem fio
- Controle de fluxo
	- Adequar a velocidade em que dois nós adjacentes transmitem os quadros de modo a evitar transmissões a uma taxa superior à capacidade do outro nó processar
- Detecção de erro
	- Erros podem ser introduzidos pela atenuação do sinal e ruídos eletromagnéticos
	- Adição de bits de detecção de erros no quadro sendo transmitido
	- Sinaliza o emissor para que este possa retransmitir ou descarta o quadro
- Correção de erros
	- Receptor identifica e corrige os erros sem que seja necessário retransmitir o quadro
- Half-duplex e full-duplex
	- Full-duplex, os nós em ambas as extremidades do enlace podem transmitir ou receber pacotes ao mesmo tempo
	- Half-duplex, um nó não pode transmitir e receber pacotes ao mesmo tempo

## Implementação
> Na maior parte, a camada de enlace é implementada em um adaptador de rede, também conhecido como placa de (interface) de rede

Lado transmissor
- Encapsula datagrama em um quadro
- Adiciona bits para entrega confiável, detecção de erros, controle de fluxo, etc
Lado receptor
- Recebe o quadro inteiro
- Busca por erros, etc
- Extrai datagrama e repassa para a camada de rede

Adaptador é uma unidade semiautônoma, no núcleo do adaptador de rede está o controlador da camada de enlace que executa vários serviços da camada de enlace. A maior parte da funcionalidade da camada de enlace é realizada em hardware
## Detecção e correção de erros
Considere:
- D = dados a serem protegidos (incluindo cabeçalho)
- EDC = bits de detecção e correção de erros
![[Pasted image 20251126154449.png|Diagrama detecção e tratamento de erros]]
- Detecção de erros não é 100% confiável
	- Aumentar o número de bits de detecção e correção aumenta a confiabilidade
	- Porém, aumenta o tempo de processamento
- Técnicas de detecção de erros
	- Verificação de paridade
		- Uso de um único bit de paridade
		- Inclui um bit de paridade adicional cujo valor é definido em função do número de bits 1 nos dados a serem transmitidos
		- Número de 1s em D + bit de paridade = número par
	- Bit de paridade bidimensional
		- Detecta e corrige único erro
		- Conhecida como correção de erros de repasse
		- Considera a paridade de linhas e colunas, e quando uma linha ou uma coluna não bate a paridade correta, corrige o dado
		- ![[Pasted image 20251126155116.png|Paridade e correção]]
	- Soma de verificação
		- Facilidade de implementação em software
		- Usado nas camadas superiores
		- Emissor:
			- D bits de dados são tratados como uma sequência de números inteiros de K bits
			- Números inteiros são somados
			- Calculado o complemento de 1 e adicionado aos dados
		- Receptor:
			- Verifica a soma de verificação calculando o complemento de 1 da soma dos dados recebidos
			- Se o valor calculado for igual ao valor recebido não detectou erros
	- Verificação de Redundância Cíclica
		- Também conhecida como códigos polinomiais
		- Considera a cadeia de bits a ser enviada como um polinômio cujos coeficientes são 0s e 1s
		- Uso de padrão gerador G, de tamanho r + 1 bits
		- G é padronizado (8, 12, 16, e 32 bits), com bit mais significativo igual a 1
		- ![[Pasted image 20251126155627.png|Redundância cíclica]]
		- Para uma dada parcela de dados D, de tamanho d, o emissor escolherá R bits adicionais, de tamanho r, e o anexará a D, de modo que o padrão de D + R bits resultante (interpretado como um número binário) seja divisível exatamente por G (aritmética de módulo 2)
		- Se resto da divisão for diferente de zero, erro foi detectado
		- Técnica pode detectar erros de rajada de menos de r+1 bits
		- ![[Pasted image 20251126162745.png|Exemplo de entrada]]
			- Divisão XOR
				- Fazer XOR a cada etapa do gerador com os dados + R zeros
				- Se a palavra que está sendo dividida começa com 0, XOR com palavra de zeros em vez do gerador
				- Resto vai ser adicionado na palavra
## Protocolos de acesso múltiplo
Dois tipos de enlaces de redes:
- Ponto a ponto
	- Único remetente em uma extremidade do enlace e único receptor na outra extremidade do enlace
- Difusão (broadcast)
	- Presença de vários nós remetentes e receptores, todos conectados ao mesmo canal de transmissão único e compartilhado

Com um único canal de transmissão compartilhado, duas ou mais transmissões simultâneas dos nós podem interferir uma com a outra. Protocolos de acesso múltiplo (MAC) são algoritmos distribuídos que determinam como os nós compartilham o canal, determinando, por exemplo, quando um nó pode transmitir. Comunicação sobre o compartilhamento do canal faz uso do próprio canal.

Protocolo ideal (canal de broadcast de taxa R bps):
- Quando um nó quer transmitir, este o faz à taxa R
- Quando M nós querem transmitir, cada um pode transmitir a uma taxa média de R/M
- Completamente descentralizado
	- Não há um nó especial para coordenar as transmissões e nós não precisam estar sincronizado
- Simples

Três classes de protocolos:
- Protocolos de divisão de canal
	- Divide o canal em "partes menores"
	- Divisão por quadros temporais, por frequência, por código
	- Reserva parte para o uso exclusivo do nó
	- Divisão eficiente e justa do canal em cargas elevadas
	- Ineficiente com uma carga baixa
- Protocolos de acesso aleatório
	- Canal não é dividido, colisões podem ocorrer
	- Identificação de colisão e retransmissão
	- Eficiente com uma carga baixa
		- Único nó pode utilizar toda a capacidade do canal
	- Ineficiente com um carga elevada
		- Atrasos associados às colisões
- Protocolos de revezamento
	- Acesso ao canal bem coordenado de modo a evitar colisões
	- Procuram combinar as vantagens das duas classes de protocolos
### Protocolos de divisão de canal
#### Time Division Multiple Access (TDMA)
> Canal é dividido em quadros temporais, os quais por sua vez são divididos em N compartimentos, um para cada nó
- Sempre que um nó tiver dados para enviar, ele transmite estes dados durante o compartimento atribuído a ele no quadro temporal rotativo
- Tamanhos dos quadros são escolhidos de modo que um único quadro possa ser transmitido durante um compartimento
- Vantagens:
	- Elimina colisões
	- Justo
- Desvantagens:
	- Velocidade de transmissão é limitada a R/N bps
	- Compartimentos não utilizados ficam ociosos
#### Frequency Division Multiple Access (FDMA)
> Divisão de um canal de H hz em frequências diferentes (cada uma com largura de banda H/N hz)
- Uma frequência diferente é atribuída a cada nó, que pode utilizá-la a qualquer hora
- Possui as mesmas vantagens e desvantagens do TDMA
#### Code Division Multiple Access (CDMA):
> Atribui um código diferente (único) a cada nó
- Todos os usuários compartilham da mesma frequência, mas cada nó usa seu código exclusivo para codificar os bits de dados que envia
	- Sinal codificado
		- Dados originais X código
	- Sinal decodificado
		- Extraído a partir do sinal codificado e do código do emissor
- Se os códigos forem escolhidos cuidadosamente, permite que múltiplos nós possam transmitir simultaneamente e, ainda assim, consigam que seus respectivos receptores recebam corretamente os bits codificados pelo remetente, sem interferências dos demais nós
- Sistema utilizado principalmente em canais de transmissão sem fio (celular, satélite, etc)
![[Pasted image 20251126175747.png|Exemplo CDMA]]
### Protocolos de acesso aleatório
Quando nó possui dados a serem transmitidos:
- Transmite usando-se a capacidade máxima do canal (taxa R)
- Não há uma coordenação a priori entre os nós
- Dois ou mais nós transmitindo ao mesmo tempo resulta em colisão
- Espera aleatória para a retransmissão dos dados
Especifica:
- Como detectar colisões
- Como se recuperar de colisões
#### Slotted ALOHA
Pressupõe:
- Todos os quadros possuem o mesmo tamanho L bits
- Tempo é dividido em intervalos de tamanho L/R segundos
	- Suficiente para transmitir um quadro
- Nós começam a transmitir quadros somente no início dos intervalos
- Nós estão sincronizados (conhecimento dos intervalos)
- Se 2 ou mais nós transmitirem em um mesmo intervalo, todos os nós detectarão a colisão
- Tenta transmitir, se colidir, tenta de novo com probabilidade P até sucesso
- Vantagens:
	- Permite que um único nó transmita continuamente à taxa total do canal
	- Descentralizado
		- Só exige sincronia
	- Simples
- Desvantagens:
	- Intervalos ociosos
	- Desperdício de intervalo quando ocorre uma colisão
![[Pasted image 20251126180403.png|Slotted ALOHA]]
#### ALOHA
- Simples
- Não requer sincronização dos intervalos
- Aumento na probabilidade de colisão
![[Pasted image 20251126180603.png|ALOHA]]
#### Carrier Sense Multiple Access (CSMA)
- Nó ouve o canal antes de transmitir
- Se um quadro estiver sendo transmitido, nó esperará por um período de tempo aleatório, quando então sondará novamente o canal
- Se canal estiver ocioso, nó transmite todo o quadro
- Colisões ainda podem ocorrer
	- Atraso de propagação pode dificultar a percepção dos nós sobre a utilização do canal
	- Quadro transmitido é descartado
#### CSMA/CD (Collision Detection)
- Detecção de colisão:
	- Colisões são detectadas rapidamente
	- Transmissão é abortada imediatamente, o que evita o desperdício do canal
### Protocolos de revezamento
> Protocolos de divisão de canal

Duas abordagens:
- Uso de seleção
- Passagem de permissão

Protocolo de seleção:
- Nó mestre seleciona cada um dos nós por alternância circular
- Considerações:
	- Elimina as colisões e os intervalos vazios
	- Atraso associado à seleção
	- Falha do nó mestre compromete o sistema

Protocolo de passagem de permissão:
- Quadro especial conhecido como token (permissão) é passado entre os nós em ordem pré-estabelecida
- Quando nó possui token, este pode transmitir um número máximo de quadros
- Considerações:
	- Passagem de token descentralizada e com alta eficiência
	- Problemas com a perda/retenção do token
## Endereçamento
### Endereçamento em LANs
- Endereço IP
	- Endereço da camada de rede (32 ou 128 bits)
	- Utilizado para mover um datagrama até sua rede destino
- Endereço LAN
	- Usado para mover datagrama de uma interface para outra interface fisicamente conectada (mesma rede)
	- Na maioria das redes este endereço possui 48 bits (6 bytes)
- Cada adaptador na rede possui um único endereço, também chamado de endereço MAC (Media Access Control)
	- Permanente
	- Expresso em notação hexadecimal
	- Alocação feita pelo IEEE
		- Garantia de que endereços serão únicos
		- Fabricantes de adaptadores compram porções de endereços MAC do IEEE
- Analogia:
	- MAC: similar ao CPF
		- Adaptador de rede pode ser movido de uma rede para outra
	- IP: similar a um endereço postal
		- Depende da rede na qual o nó está vinculado

Envio de um quadro de um nó A para um nó B:
- Adaptador do nó A insere o endereço do adaptador do nó B no quadro
- Quadro é então enviado pelo enlace
- Quadro é recebido (por todos os nós)
- Cada adaptador verifica o destino do quadro
	- Se destino for adaptador, este extrai o datagrama e repassa para o nó pai
	- Se destino for outro adaptador, este o descarta
![[Pasted image 20251126182754.png|Quadro]]
Suporte a endereço de broadcast:
- Todos os nós recebem e tratam o quadro
- Endereço de broadcast é formado por 48 uns
	- FF-FF-FF-FF-FF-FF na notação hexadecimal
### Protocolo de resolução de endereço
> Como determinar o endereço MAC de uma máquina conhecendo somente seu endereço IP?

- Address Resolution Protocol (ARP)
- Cada nó na LAN (Host ou Roteador) possui uma tabela ARP
- Provê mapeamento de endereços IP para endereços MAC
	- Similar ao DNS
	- Campos
	- Endereço IP
	- Endereço MAC
	- TTL (Time To Live)
		- Tempo depois do qual mapeamento é descartado (tipicamente 20 min)

Funcionamento:
- Nó A quer enviar um datagrama para o nó B
- Endereço MAC de B não se encontre na tabela ARP de A
- A envia um pacote especial (query) contendo o endereço IP de B usando o endereço de broadcast
	- Todas as máquinas na LAN recebem o pacote
	- B recebe o pacote ARP e responde para A com um outro pacote ARP contendo seu endereço MAC
		- Quadro é enviado somente para A (unicast)
	- A recebe quadro de B e salva o par endereço IP/endereço MAC na sua tabela
- ARP é plug and play
	- Nós criam suas tabelas ARP sem a intervenção de um administrador de rede

Roteamento para outra LAN:
- Envio de um datagrama de um nó X para um nó Y via um roteador R
- Roteador R mantém duas tabelas ARP, uma para cada rede
![[Pasted image 20251126183322.png|Exemplo de roteamento]]
### Dynamic Host Configuration Protocol
> Permite que um host dinamicamente obtenha um endereço IP a partir de um servidor
- Provê suporte a usuários móveis
- Endereços são temporários
- Host pode renovar a permissão para utilizar um endereço
- Endereços podem ser reutilizados
![[Pasted image 20251126183954.png|Diagrama DHCP]]
Protocolo cliente-servidor
- Presença de um servidor DHCP em cada sub-rede ou presença de agente de repasse DHCP (normalmente roteador)
Processo de quatro fases:
- Descoberta de servidor DHCP
	- Host que necessita de endereço IP envia uma mensagem de descoberta DHCP
	- Uso do endereço IP de broadcast (255.255.255.255)
- Oferta de serviço DHCP
	- Servidor DHCP ao receber mensagem de descoberta DHCP responde com uma mensagem de oferta DHCP
		- Mais de um servidor pode responder
	- Cada mensagem de oferta contém o identificador da transação, o endereço IP proposto, a máscara de rede e um tempo de permissão de uso
	- Mensagem contém o endereço de IP do servidor e é destinada para o endereço IP de broadcast (255.255.255.255)
- Requisição DHCP
	- Cliente escolhe uma dentre as diferentes ofertas e envia uma mensagem de requisição DHCP contendo os parâmetros da oferta
- Reconhecimento DHCP
	- Servidor DHCP responde com uma mensagem DHCP de reconhecimento
- Comunicação via UDP
![[Pasted image 20251126184401.png|Comunicação DHCP]]
## Redes Ethernet
> Tecnologia de redes locais dominante

- Serviço sem conexão e não confiável
	- Não há handshaking entre adaptadores de origem e destino
	- Adaptador destino não envia qualquer mensagem de reconhecimento
		- Fluxo de datagramas enviados para a camada de rede podem ter espaços vazios (gaps)
		- Espaços vazio serão completados se aplicação estiver utilizando o TCP, senão, espaços vazios serão perceptíveis para a aplicação
- Uso de um protocolo CSMA/CD
	- Adaptador não transmite se sentir a transmissão de outro adaptador
	- Adaptador que está transmitindo aborta a transmissão quando detecta a transmissão de outro adaptador
	- Antes que uma retransmissão seja feita, adaptador espera um período de tempo aleatório
- Retrocesso exponencial
	- Adaptar as tentativas de retransmissão para a carga estimada da rede
	- Primeira colisão: escolhe K entre {0,1}
		- Atraso é K x 512 o tempo de transmissão de um bit
	- Segunda colisão: escolhe K entre {0,1,2,3}
	- Após dez ou mais colisões: escolhe K entre {0, 1, 2, 3, 4,…, 1023}

Estrutura de um quadro Ethernet:
- Adaptador que está transmitindo encapsula um datagrama (IP ou de outro protocolo de rede) em um quadro Ethernet
- Final de um quadro é indicado pela ausência de corrente
	- Preâmbulo (8 bytes)
	- 7 bytes com o padrão 10101010 seguido de 1 byte com o padrão 10101011
	- Utilizado para sincronizar as “taxas dos relógios” do emissor e do receptor
- CRC (4 bytes)
	- Calculado a partir dos demais bits do quadro (exceto preâmbulo)
	- Verificado no receptor
		- Caso erro seja detectado, quadro é descartado
- Endereço de destino (6 bytes)
	- Endereço MAC do adaptador destino
	- Se adaptador recebe quadro com endereço destino igual ao seu ou com o endereço de broadcast, quadro é passado para o protocolo da camada de rede
	- Caso contrário, quadro é descartado
- Endereço de origem (6 bytes)
	- Endereço MAC do adaptador origem
- Tipo (2 bytes)
	- Utilizado para a demultiplexação de datagramas
	- Indica o protocolo da camada de rede para o qual o datagrama deve ser repassado
	- Na maioria das vezes é o protocolo IP, contudo outros protocolos são suportados
- Campo de dados (46 a 1500 bytes)
	- Carrega o datagrama IP
	- Se datagrama IP for menor que 46 bytes, deve-se rechear o campo de dados até completar o tamanho mínimo
	- Dados passados para a camada de rede incluem o recheio
	- Camada de rede usa o campo de comprimento contido no cabeçalho do datagrama IP para remover o recheio

Tecnologia:
- 10Base-T e 100Base-T
- Número 100 refere-se à velocidade máxima de transmissão (Mbps)
- Base indica que não há uma divisão por frequência
- T indica tratar-se de cabo par trançado de fios de cobre
- Distância máxima entre dois nós é de 100 metros
	- Diminuição da potência do sinal
	- Distância máxima pode ser aumentada através do uso de repetidores
		- Repetidor (passive hub) é um dispositivo de camada física que atua sobre bits individuais (ao invés de quadros) e tem múltiplas interfaces
		- Quando um bit chega a uma interface, o repetidor recria o bit, reforçando seu sinal, transmitindo-o para todas as outras interfaces
		- Repetidores também possuem funções de gerência de redes (intelligent hubs)
			- Isolamento de adaptadores com problema
			- Coleta de informações para administrador
## Interconexão de redes locais
- Uma instituição (empresa, universidade, hospital) pode possuir muitas LANs
- Como realizar a interconexão entre elas?
	- Uso de repetidores (hubs) e comutadores (switches)
##### Repetidores
- Modo mais simples de interconectar LANs
- Normalmente organiza-se uma hierarquia de repetidores
	- Uso de um hub de backbone
	- Cada nível define um segmento de LAN
	- ![[Pasted image 20251126195811.png|Esquema repetidores]]
- Vantagens:
	- Possibilita a comunicação interdepartamental entre hospedeiros localizados em LANs diferentes
	- Amplia a distância máxima entre qualquer par de nós da LAN
	- Projeto multinível provê maior controle dos segmentos
	- Hubs defeituosos podem ser desconectados
- Desvantagens:
	- Criação de um grande domínio de colisão
		- Se um nó na Ciência da Computação e um nó na Engenharia Elétrica transmitirem ao mesmo tempo irá haver colisão
	- Uso de uma mesma tecnologia de LAN em todos os segmentos
##### Comutadores
> Dispositivos da camada de enlace (switching hubs)
- Armazenam e repassam quadros
- Repassam quadros com base em endereços da LAN de destino
- Quando do repasse de um quadro, dispositivo usa o CSMA/CD para acessar o segmento
- Transparente
	- Hospedeiros não estão cientes da presença de pontes
- Plug and play, não precisam ser configurados
- ![[Pasted image 20251126200036.png|Esquema comutadores]]
- Vantagens:
	- Não há limites ao tamanho de uma LAN
	- Divisão da LAN em segmentos com domínios de colisão distintos (filtragem de quadros)
		- ![[Pasted image 20251126200159.png|Domínios de colisão]]
	- Possibilidade de interconectar diferentes tecnologias de LAN
		- ![[Pasted image 20251126200225.png|Diferentes tecnologias]]
Repasse e filtragem:
- Filtragem é a capacidade de um comutador determinar se um quadro deve ser repassado para alguma interface ou se deve apenas ser descartado
	- Feito com uma tabela de comutação
	- Contém registros para alguns nós da LAN
		- Endereço MAC do nó
		- Interface que leva em direção ao nó
		- Horário em que o registro foi adicionado na tabela
			- Entradas são descartadas após um período de tempo
- Comutador aprende quais hospedeiros podem ser alcançados através de quais interfaces
	- Quando um quadro é recebido, comutador aprende a localização do emissor (segmento de LAN emissor)
	- Par emissor/localização é armazenado na tabela de comutação

![[Pasted image 20251126200508.png|Exemplo de repasse]]
- Supondo que C envie um quadro para D e D responda com um quadro para C
	- Comutador recebe o quadro e registra que C pode ser encontrado pela interface 1
	- Não localiza D nos registros
	- Repassa D para todas as interfaces
	- D recebe o quadro
	- D Responde
	- Comutador recebe o quadro e registra que D pode ser encontrado pela interface 2
	- Comutador repassa o quadro para interface 1 para C

Comutadores versus roteadores:
- Ambos são dispositivos do tipo armazena e repassa
	- Roteadores: dispositivos da camada de rede (repasse (principalmente) em função do endereço IP)
	- Comutadores: dispositivos da camada de enlace (repasse em função do endereço MAC)
## Redes locais virtuais
> Tem por objetivo criar redes (segmentos lógicos) isoladas de modo a evitar a propagação de tráfego de uma rede para outra

- Comutadores controlam a transmissão de quadros entre segmentos de redes distintos
- Um comutador que suporta VLANs permite que diversas redes locais virtuais sejam executadas por meio de uma única infraestrutura física
	- Hospedeiros dentro de uma VLAN se comunicam como se (apenas) eles estivessem conectados ao comutador
	- Portas (interfaces) do comutador são divididas em grupos pelo administrador da rede
![[Pasted image 20251126201310.png|VLANs]]

### Entroncamento de VLANs
> Uma porta especial em cada comutador é configurada como uma porta de tronco para interconectar dois comutadores

Comutadores contendo VLANs distintas podem ser integrados uns aos outros, porém, isso não permitiria crescimento:

![[Pasted image 20251126201346.png|N VLANs exigiriam N portas]]
Para isso, a porta de tronco pertence a todas as VLANs e quadros enviados a qualquer VLAN são encaminhados pelo enlace de tronco ao outro comutador
![[Pasted image 20251126201429.png|Porta de tronco]]
Para identificar a qual VLAN um quadro chegando no tronco pertence usa-se um quadro ethernet estendido. Esse quadro consiste de um quadro padrão acrescido de um rótulo de VLAN (4 bytes)
## Protocolo ponto a ponto
> PPP
- Protocolo da camada de enlace que opera sobre um enlace ponto a ponto
	- Conecta diretamente dois nós, um em cada extremidade do enlace
	- Simples
		- Não há necessidade de controle de acesso ao meio
		- Não há necessidade de endereçamento MAC
	- Protocolo deve estar habilitado a suportar múltiplos protocolos de camada de rede (não apenas o IP) que executam sobre o mesmo enlace físico ao mesmo tempo
	- Detecção de erros (nenhuma correção)
	- Protocolo não deve impor nenhuma restrição sobre os dados que aparecem nos quadros, isto é, não pode proibir certos padrões de bits
	- Negociação do endereço da camada de rede
		- Protocolo deve fornecer um mecanismo para que as camadas de rede comunicantes aprendam ou configurem mutuamente seus endereços de camada de rede
## Preenchimento de bytes
- Requisito de transparência: campo de dados deve ser capaz de incluir o valor do campo de flag
- Valor <01111110> recebido é dado ou flag?
- Emissor
	- Adiciona byte de controle extra 01111101 antes de cada 01111110 no campo de dados ou antes do próprio byte de controle
- Receptor:
	- Ao receber byte 01111110 precedido por um byte 01111101 descarta o primeiro byte e continua a recepção dos dados
![[Pasted image 20251126202006.png|Preenchimento de bytes]]