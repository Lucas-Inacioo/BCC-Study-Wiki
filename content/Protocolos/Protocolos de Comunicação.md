> Um protocolo define o formato e a ordem das mensagens trocadas entre duas ou mais entidades comunicantes, bem como as ações realizadas na transmissão e/ou recebimento de uma mensagem ou outro evento.

Um protocolo representa um conjunto de regras que controla o formato e o significado das mensagens trocadas entre entidades pares contidas em uma camada
* Entidades usam o protocolo para implementar uma definição de serviço
* Diferentes protocolos podem ser utilizados na implementação de um mesmo serviço

![[Pasted image 20251003220726.png|Representação de um protocolo]]
## Descrição de um protocolo
* Inclui:
	* Definição da funcionalidade provida
	* Pressuposições sobre o ambiente de execução
	* Descrição das PDUs trocadas
	* Codificação de cada PDU
	* Regras para o envio e recepção das PDUs

## Classes de serviço
* Uma camada pode oferecer dois tipos de serviços à camada superior
	* Serviço sem conexão
		* Baseado no sistema postal
	* Serviço orientado a conexão
		* Baseado no sistema telefônico
* Serviço pode ser ou não ser confiável
	* Implementação de confiabilidade aumenta o tempo de transmissão (overhead)

![[Pasted image 20251003221337.png|Exemplo de serviços]]
#### Serviço orientado a conexão
> Uma conexão deve ser primeiramente estabelecida pelos usuários do serviço antes que estes possam trocar informações

* Durante a fase de estabelecimento da conexão os usuários e o provedor negociam as condições sob as quais a conexão será mantida
* Após a troca de informações, a conexão é encerrada
* Usuários podem encerrar a conexão ao término da troca de informações
* Provedor pode encerrar a conexão mediante a impossibilidade de manter a qualidade de serviço estabelecida anteriormente
##### Serviço orientado a conexão confiável
* Adequado para a transferência de arquivos
* Classificado em:
	* Fluxo de mensagens confiável
	* Fluxo de bytes confiável
###### Fluxo de mensagens confiável
> Limites das mensagens são preservados
* Exemplo: Duas mensagens de 512 bytes, chegam como duas mensagens de 512 bytes, ao invés de uma mensagem de 1024 bytes
###### Fluxo de bytes confiável
> Dados são enviados como um fluxo de bytes, sem limites individuais de mensagens
* Exemplo: 1024 bytes chegam ao receptor, não é possível dizer se estes foram enviados como uma única mensagem de 1024 bytes, duas mensagens de 512 ou até mesmo 1024 mensagens de 1 byte cada
##### Serviço orientado a conexão não confiável
* Adequado para aplicações nas quais os atrasos introduzidos pelas confirmações e/ou retransmissões são inaceitáveis
	* Tráfego de voz digital por Voice over IP (VoIP)
#### Serviço sem conexão
> A troca de mensagens entre usuários não requer uma fase preliminar. Mensagem pode ser enviada tão logo esteja disponível

* Três tipos básicos de serviços sem conexão:
	* Datagrama não confiável
	* Datagrama confirmado
	* Solicitação/resposta
##### Datagrama não confiável
> Mensagem é enviada sem qualquer tipo de confirmação ao emissor

* Classe de serviço também conhecida apenas como datagrama

![[Pasted image 20251003222634.png|Exemplo de datagrama não confiável]]
##### Datagrama confirmado
> Emissor recebe confirmação de que mensagem enviada chegou (ou não) ao seu destino

* Envio da confirmação é responsabilidade da camada (provedor do serviço) e não do receptor da mensagem

![[Pasted image 20251003222924.png|Exemplo de datagrama confirmado]]
##### Solicitação/resposta
> Emissor envia mensagem contendo solicitação, a qual deve ser explicitamente respondida pelo receptor

* Pode ser ou não confiável

![[Pasted image 20251003223105.png|Exemplo de solicitação/resposta]]

