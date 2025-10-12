> Ponto final de um canal de comunicação entre duas máquinas

Socket do UDP é identificado por meio de:
- Endereço IP da máquina destino (32 bits)
- Número da porta de destino (16 bits)

Um host, ao receber um segmento UDP:
- Verifica número da porta de destino
- Direciona o segmento UDP para o socket correspondente ao número da porta

Socket do TCP é identificado por meio de
- Endereço IP da máquina de origem
- Número da porta de origem
- Endereço IP da máquina de destino
- Número da porta de destino

Um host, ao receber um segmento TCP, usa todos os quatro valores para direcionar um segmento recebido para o socket apropriado, sendo que o host pode suportar vários sockets simultaneamente.

![[Pasted image 20251012023945.png|Ilustração sockets]]
## Implementação em JAVA
### Comunicação via UDP
Uso das classes <span style="color:#00b0f0">DatagramPacket</span> e <span style="color:#00b0f0">DatagramSocket</span>
- <span style="color:#00b0f0">DatagramPacket</span> representa um datagrama (segmento UDP)
- <span style="color:#00b0f0">DatagramSocket</span> representa um socket para o envio e recebimento de datagramas
#### Classes e métodos
🚧🚧🚧🚧🚧🚧🚧🚧 **A ser implementado...** 🚧🚧🚧🚧🚧🚧🚧🚧

#### Estrutura entidade cliente
- Abre um socket
- Envia/recebe mensagens (datagramas) de acordo com o comportamento desejado
- Fecha o socket
![[Pasted image 20251012031321.png|Entidade cliente]]
#### Estrutura entidade servidor
- Abre um socket
- Recebe/envia mensagens (datagramas) de acordo com o comportamento desejado
- Fecha o socket
![[Pasted image 20251012031336.png|Entidade servidora]]
### Comunicação via TCP
Uso das classes <span style="color:#00b0f0">Socket</span> e <span style="color:#00b0f0">ServerSocket</span>
- Classe <span style="color:#00b0f0">Socket</span> representa um socket utilizado por uma entidade cliente (faz requisições)
- Classe <span style="color:#00b0f0">ServerSocket</span> representa um socket utilizado por uma entidade servidora (aceita requisições)
#### Classes e métodos
🚧🚧🚧🚧🚧🚧🚧🚧 **A ser implementado...** 🚧🚧🚧🚧🚧🚧🚧🚧
#### Estrutura entidade cliente
- Abre um socket
- Abre fluxos de entrada e saída de dados para o socket
- Envia/recebe mensagens usando os fluxos de entrada e saída de dados de acordo com o comportamento desejado
- Fecha os fluxos de dados
- Fecha o socket
#### Estrutura entidade servidora
- Abre um socket servidor e espera por requisição de conexão
- Abre fluxos de entrada e saída de dados para o socket cliente
- Recebe/envia mensagens usando os fluxos de entrada e saída de dados de acordo com o comportamento desejado
- Fecha os fluxos de dados
- Fecha os sockets