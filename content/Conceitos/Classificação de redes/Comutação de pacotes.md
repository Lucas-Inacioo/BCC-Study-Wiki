> Dados são transmitidos de forma discreta, em pedaços.

* Transporte fim a fim de dados é dividido em pacotes
* Pacotes compartilham os recursos da rede
* Pacotes são transmitidos usando-se a capacidade total da banda de transmissão
* Recursos necessários podem exceder os recursos disponíveis

## Store-and-forward (armazena e reenvia)
> Técnica de transmissão utilizada na comutação de pacotes

* Pacote deve estar completamente disponível para ser transmitido
* Pacotes ficam armazenados em filas associados a cada link de saída (output buffer/queue)
* Pacotes sofrem uma multiplexação estatística (ordem não definida)

![[Pasted image 20250926231117.png|Diagrama comutação de pacotes]]
## Segmentação de mensagens
> Fragmentação de mensagens longas antes de transmiti-las pela rede.

![[Pasted image 20250926232411.png|Representação segmentação]]
### Comparação
* Mensagem de 7.5Mbits
* Transmissão de 1.5Mbps
* Três enlaces
##### Sem segmentação
Tempo total = 3 * (7.5/1.5) = 15 segundos
![[Pasted image 20250928190420.png|Diagrama transmissão sem segmentação]]
##### Com segmentação
* Mensagem quebrada em 5000 pacotes
* Cada pacote tem: 7.5 mega / 5000 = 1500 bits
* 1ms para transferir um pacote em um link
* Pipelining permite cada link trabalhar em paralelo
* Tempo final de 5.002 segundos
![[Pasted image 20250928191659.png|Diagrama transmissão com fragmentação]]
## Classificação
### Rede de datagramas
> Endereço destino no pacote define o próximo elemento destino

* Rotas não são pré-definidas
### Rede de circuitos virtuais
> Cada pacote contém um identificador de circuito que determina o próximo elemento destino

* Rota é pré-determinada durante o estabelecimento do circuito e não se altera até que o circuito seja desfeito