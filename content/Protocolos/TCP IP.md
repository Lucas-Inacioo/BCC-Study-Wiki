> Modelo de referência adotado na Internet

* Estruturado em cinco camadas de protocolos:
	* Camada física
		* Transmissão de bits em um canal de comunicação 
	* Camada de enlace
		* Transporte de dados entre elementos de rede vizinhos
	* Camada de rede
		* Roteamento de datagramas da origem para o destino
	* Camada de transporte
		* Transferência de dados entre processos em execução em máquinas distintas
	* Camada de aplicação
		* Contém um conjunto de protocolos de suporte a aplicações de rede
## OSI x TCP/IP
![[Pasted image 20251004004049.png|Comparação modelos OSI e TCP/IP]]
## TCP
> Transmission Control Protocol.

![[Pasted image 20251004003900.png|Protocolos e camadas]]
### Características
- Protocolo ponto a ponto
	- Um emissor e um receptor
	- Multicast de mensagens não é suportado
- Protocolo orientado a conexão
	- Troca de mensagens de controle inicializa o estado do emissor e do receptor antes da troca de dados propriamente dita
- Protocolo de transporte confiável
	- Entrega das mensagens em ordem
- Implementa controle de fluxo e congestionamento
	- Uso de janelas
- Uso de buffers tanto no emissor quanto no receptor
- Fluxo de dados bidirecional
	- Quantidade máxima de dados que pode ser enviada em um segmento é delimitada por uma variável, chamada Maximum Segment Size (MSS)
		- MSS é definida em função do tamanho máximo do quadro da camada de enlace que pode ser transmitido pelo hospedeiro local
		- Maximum Transmission Unit (MTU)
		- MSS é definida de forma que um segmento TCP (encapsulado em um datagrama IP) possa ser transmitido utilizando um único quadro da camada de enlace

![[Pasted image 20251012052716.png|Visualização protocolo TCP]]
![[Pasted image 20251012052938.png|Estrutura de um segmento TCP]]
#### Sequência e reconhecimento
É utilizado um número de sequência para a identificação sequencial dos dados enviados pelo remetente para o destinatário, que não identifica os pacotes, mas sim a sequência de bytes, demonstrando qual o número do primeiro byte de dados do segmento.

O número de sequência é escolhido (em ambos os lados) de forma aleatória durante o estabelecimento da conexão. Dessa forma, minimiza a possibilidade de que um segmento de uma conexão já encerrada entre dois hospedeiros, mas ainda presente na rede, possa ser tomada por um segmento válido em uma conexão posterior entre estes dois hospedeiros, assumindo-se o uso das mesmas portas.

Além disso, é utilizado um número de reconhecimento, indicando o número de sequência do próximo byte esperado do outro lado visando confirmar o recebimento de dados, por meio de mensagens de reconhecimento acumulativas.

O TCP não define a política do receptor quando este recebe segmentos fora da ordem, sendo uma questão de implementação a decisão de descartar ou manter.

![[Pasted image 20251012172836.png|Ilustração comunicação TCP]]
#### Campo de flag
Composto por 8 bits, indicando:
- ECE (Explicit Congestion Notification Echo)
	- Sinalizar que um dado elemento intermediário (e.g., roteador) identificou um alto volume de dados. Isto é, um congestionamento que, se não tratado, pode resultar no descarte de pacotes
	- Destinatário do segmento TCP define o flag ECE (ECE = 1) na mensagem de reconhecimento
- CWR (Congestion Window Reduced)
	- Definido quando o emissor recebe um segmento com o flag ECE definido
	- Uso deste mecanismo (ECE/CWR) depende de suporte de rede
- PSH
	- Indica que o destinatário deve passar os dados para a camada superior imediatamente
- URG
	- Usado para indicar que há dados nesse segmento que a entidade da camada superior do lado remetente marcou como urgentes
	- Localização do último byte desses dados é indicada pelo campo de ponteiro de urgência
	- Primeiros bytes do segmentos são definidos como urgentes
- ACK
	- Usado para indicar se o valor carregado no campo de reconhecimento é válido, isto é, segmento contém um reconhecimento para um segmento que foi recebido com sucesso
- SYN
	- Usado para sincronizar os números de sequência e estabelecer a conexão
	- Campo número de sequência contém o número de sequência inicial do emissor do segmento
- FIN
	- Emissor do segmento indica que não enviará mais dados
	- Usado para encerrar uma conexão
- RST
	- Quando um segmento RST é recebido, a entidade receptora deve responder imediatamente encerrando a conexão
	- Usado para indicar um encerramento anormal da conexão
#### Campo de opções
> Opcional e de comprimento variável

Este campo normalmente não é utilizado. Contudo, pode ser utilizado em processos de negociação durante o estabelecimento de uma conexão, como para negociação do tamanho do MSS.

O comprimento do campo é determinado pelo campo comprimento do cabeçalho, um campo de 4 bits, expressando o número de palavras de 32 bits contidas no cabeçalho, o que indiretamente define o tamanho do campo de opções, uma vez que seu comprimento será igual ao comprimento do cabeçalho – tamanho mínimo do cabeçalho.
#### Temporização de retransmissão
> Como definir o timeout para implementar a retransmissão de mensagens?

É necessário notar que o tempo de timeout deve ser maior que RTT, porém, o RTT é uma medida variável, fazendo com que ao definirmos um tempo de timeout muito pequeno, causemos timeouts prematuros e, portanto, retransmissões desnecessárias. Por outro lado, um timeout muito grande resulta em reação tardia à perda de segmentos.

Com isso, surge a necessidade de estimar o RTT, que pode ser feito com a utilização de amostras (RTT_Amostral):
- Tempo transcorrido desde a transmissão de um segmento até a chegada da confirmação de sua recepção
- Segmentos retransmitidos são ignorados na escolha de uma amostra
- Uso da média das amostras recentemente aferidas, e não apenas o valor da última amostra, evitando a variabilidade amostral

Outra opção é a utilização de uma média ponderada exponencial:
- Permite que a influência de amostras passadas no valor atual do RTT_Estimado decresça exponencialmente
- $RTT_{Estimado} = (1- α)*RTT_{Estimado} + α*RTT_{Amostral}$
- Geralmente, $α = 0.125$

![[Pasted image 20251012175016.png|Gráfico da variação do RTT estimado ao longo do tempo]]
Para definição da temporização, é utilizado o RTT_Estimado mais uma margem de segurança, na qual quanto maior a variação no valor do RTT_Amostral, maior deve ser a margem de segurança.
- $DesRTT = (1-β)*DesRTT + β*|RTT_{Amostral} - RTT_{Estimado}|$
- Geralmente, $β = 0.25$

Por fim, em função do desvio padrão (DesRTT), é calculado o intervalo de tempo de retransmissão:
- $Timeout = RTT_{Estimado} + 4*DesRTT$
### Transporte de dados confiável
O protocolo TCP provê um serviço de transferência confiável de dados fazendo uso do serviço de transferência de datagramas não confiável provido pelo IP, por meio do uso de mensagens de reconhecimento acumulativas e do uso de um único temporizador para a retransmissão das mensagens.

Para ocorrer a retransmissão de uma mensagem, deve ocorrer o esgotamento de temporização (timeout) ou recebimento de mensagens de reconhecimento duplicadas.
#### Funcionamento básico
Para entender o funcionamento, considere um transmissor simplificado, desconsiderando a ocorrência de mensagens de reconhecimento duplicadas, bem como aspectos relacionados ao controle de congestionamento e controle de fluxo.

Recepção de dados da aplicação:
- Cria segmento contendo número de sequência do próximo byte do fluxo de dados
- Inicializa temporizador se não houver temporizador ativo
- Envia segmento por meio do IP
- Atualiza número de sequência

No evento de um esgotamento de temporização:
- Retransmite segmento que está associado ao temporizador
- Reinicializa temporizador
	- Valor do timeout é normalmente duplicado ao invés de ser calculado em função do RTT
	- Busca ajudar no controle de congestionamento

Recepção de mensagem de reconhecimento:
- Se houver o reconhecimento de segmentos ainda não reconhecidos, atualiza lista de segmentos reconhecidos
- Reinicializa temporizador se houver segmentos não reconhecidos pendentes

#### Exemplos
##### 1)

![[Pasted image 20251012180102.png|Retransmissão ACK perdido]]
1. A envia `Seq=92` com 8 bytes
2. B recebe e envia `ACK=100` (cumulativo até 100), mas esse ACK se perde
3. Como A não recebe ACK dentro do RTO, o timer expira e A retransmite `Seq=92`
4. B recebe um duplicado do segmento 92 (já tinha recebido), descarta os dados e volta a enviar `ACK=100`
5. A recebe o ACK e segue em frente
----
##### 2)

![[Pasted image 20251012180241.png|Retransmissão devido à timeout (não reconhecimento de sequência)]]
1. A envia `Seq=92` (8B) e em seguida `Seq=100` (20B)
2. B recebe ambos e manda `ACK=100` e depois `ACK=120` (cumulativo de bytes recebidos), mas esses ACKs sofrem atraso/reordenação na rede
3. O timer que A armou para o mais antigo não-ACKado expira antes que algum ACK chegue
4. A retransmite `Seq=92`
5. Enquanto o retransmit vai pela rede, chegam os ACKs originais
6. O segmento retransmitido de 92 chega a B e é descartado como duplicado (B já tinha tudo) e o ACK permanece 120
----------
##### 3)

![[Pasted image 20251012181352.png]]
1. A envia `Seq=92` (8B)
2. B recebe `ACK=100`, mas há perda durante o envio
3. A envia `Seq=100` (20B)
4. B recebe e envia `ACK=120`, que por ser cumulativo, passa à A a informação que tudo foi recebido.
#### Comportamentos
Alguns comportamentos são esperados quanto ao envio de ACKs, duplicados ou não:

![[Pasted image 20251012182813.png|Respostas esperadas do destinatário]]
Usualmente, o tempo de timeout é longo, com grandes atrasos antes da retransmissão de um segmento perdido. No entanto, o TCP detecta a perda de segmentos por meio de mensagens de reconhecimento duplicadas.

Isso acontece pois o emissor envia vários segmentos em sequência, no evento de um segmento ser perdido, provavelmente o emissor receberá várias mensagens de reconhecimento duplicadas, fazendo com que ao receber múltiplas mensagens de reconhecimento (ACK duplicado) para o mesmo segmento, o transmissor supõe que o próximo segmento não reconhecido foi perdido.

Para solucionar isso, o transmissor utiliza-se da <span style="color:#00b0f0">retransmissão rápida</span>, que consiste no reenvio do segmento antes do timeout, quando no recebimento de 3 mensagens de reconhecimento duplicadas.

![[Pasted image 20251012183107.png|Retransmissão rápida]]
### Controle de fluxo de dados
> Serviço de adequação de velocidades

Aplicação que está recebendo dados pode processar estes numa velocidade inferior à velocidade de chegada de novos dados, dessa forma, surge a necessidade do controle de fluxo de dados, que adequa a taxa de transmissão com a taxa de consumo.

![[Pasted image 20251012210626.png|Estrutura do buffer no receptor]]
O receptor informa o espaço disponível para o emissor incluindo o valor de RcvWindow nos segmentos, dessa forma o emissor limita o envio de dados não reconhecidos ao valor de RcvWindow, o que garante que o buffer do receptor não irá encher.

- Suponha que o receptor descarte segmentos recebidos fora de ordem:
	- LastByteRcvd - LastByteRead <= RcvBuffer
- Espaço disponível no buffer (RcvWindow)
	- RcvWindow = RcvBuffer – (LastByteRcvd – LastByteRead)
### Gerência de conexão
> TCP é um protocolo orientado à conexão

Emissor e receptor devem estabelecer uma conexão antes da troca de segmentos de dados, quando ocorre a inicialização das variáveis de controle, como:
- Números de sequência
- Buffers
- Informações de controle de fluxo
	- RcvWindow
#### Handshake de três vias
1. Cliente envia segmento SYN ao servidor
	- Segmento especifica o número de sequência do cliente
	- Segmento não contém dados
2. Servidor recebe segmento SYN, e responde com um segmento de reconhecimento
	- Servidor aloca buffers
	- Segmento especifica o número de sequência do servidor
	- Segmento não contém dados
3. Cliente recebe segmento de reconhecimento e responde com outro segmento de estabelecimento de conexão
	- Cliente aloca buffers
	- Segmento pode conter dados
	- Valor do bit SYN é ajustado para 0 indicando que a conexão foi estabelecida

![[Pasted image 20251012211636.png|Representação handshake]]
#### Encerramento de conexão
Quando há o encerramento de uma conexão a entidade de transporte remove as informações sobre esta conexão de sua tabela de conexões, libera os recursos alocados pela conexão e envia algum sinal ao proprietário da conexão.

Qualquer entidade envolvida na conexão pode pedir o encerramento da mesma e havendo um encerramento de forma simétrico, isto é, cada direção da conexão é liberado de forma independente da outra.

1. Cliente envia segmento FIN ao servidor e inicializa temporizador
2. Servidor recebe segmento FIN e responde com uma mensagem de reconhecimento
3. Servidor envia segmento FIN e inicializa temporizador
4. Cliente recebe segmento FIN e responde com uma mensagem de reconhecimento
	- Cliente inicializa temporizador
	- Cliente responde com mensagens de reconhecimento a possíveis segmentos FIN recebidos
5. Após timeout cliente formalmente encerra conexão liberando os recursos
6. Servidor recebe mensagem de reconhecimento e encerra a conexão

![[Pasted image 20251012212905.png|Representação finalização da conexão]]
Após o envio de um segmento FIN (cliente ou servidor) e a ocorrência de um timeout antes da chegada de uma mensagem de reconhecimento, segmento FIN é reenviado, havendo, porém, um número máximo de reenvios.

Além disso, a conexão pode ser encerrada após um longo período de inatividade, o que pode ser evitado ao enviar um segmento fictício para evitar que o outro lado se desconecte.
### Congestionamento
> Resultado do envio a partir de diferentes fontes de uma grande quantidade de dados, a uma taxa superior à capacidade da rede de transmitir os dados

O congestionamento faz com que ocorra a perda de pacotes, causado pelo overflow de buffers nos roteadores, e atrasos prolongados devido às filas nos roteadores. Para tratar o congestionamento, surgem algumas abordagens.

Controle de congestionamento fim a fim
- Camada de rede não provê nenhum mecanismo para a camada de transporte detectar congestionamentos
- Tratamento é responsabilidade da camada de transporte
- Abordagem historicamente adotada pelo TCP

Controle de congestionamento apoiada pela rede
- Camada de rede provê mecanismos explícitos para a camada de transporte detectar congestionamentos
- Tratamento é responsabilidade da camada de transporte
- Abordagem utilizada nas redes ATM e mais recentemente pelo TCP