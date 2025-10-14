> User Datagram Protocol.

O UDP é um protocolo de transporte simples, baseado no [[Modelo de serviço do melhor esforço]]. Com isso, segmentos podem ser:
- Perdidos
- Entregues fora de ordem

UDP prevê:
* Serviço sem conexão
	* Não há uma fase preliminar à entrega dos dados
	* Cada segmento UDP é tratado de forma independente dos demais
* Transporte de dados não confiável
* Não provê controle de fluxo
* Não provê controle de congestionamento
* Exemplo: Transmissão de áudio e vídeo, DNS
## Características do UDP
Dadas as características do protocolo, qual a necessidade de se ter um protocolo como o UDP para transporte de dados?

- UDP possibilita um controle mais apurado sobre qual dado é enviado e quando este dado é enviado, permitindo que os dados recebidos sejam imediatamente transmitidos (sem controle de congestionamento).
- UDP não estabelece conexão, levando à um menor atraso para a transmissão dos dados, um fator crítico em algumas situações.
- UDP não mantém o estado da conexão, por isso, recursos não são consumidos para manter informações de estado, fazendo com que o servidor possa potencialmente tratar as requisições de um número maior de clientes.
- UDP possui tamanho de cabeçalho menor, se comparado ao TCP.
- Funcionalidades de confiabilidade e controle de congestionamento podem ser implementadas pela aplicação.

O protocolo UDP é normalmente utilizado em aplicações multimídia, que são toleráveis a perdas e dependem de uma taxa de transmissão mínima. Outras aplicações que usam UDP são o [[DNS]], SNMP e QUIC.

![[Pasted image 20251012044736.png|Estrutura do segmento UDP]]
## Soma de verificação
> Objetiva detectar erros na transmissão e manipulação dos segmentos

- Emissor
	- Trata o conteúdo dos segmentos como sequências de inteiros de 16 bits
	- Soma de verificação é calculada por meio da adição do complemento de 1 à soma do conteúdo do segmento
	- Valor desta soma é adicionado no seu respectivo campo
- Receptor
	- Calcula a soma de verificação do segmento recebido
	- Verifica se o valor calculado é igual ao valor armazenado, checando a ocorrência de erros
### Exemplo
Considerando a seguinte entrada:
![[Pasted image 20251012045149.png|Mensagem original]]
Primeiro, a mensagem deve ser tratada como segmentos de 16 bits, calculando sua soma bit a bit:
![[Pasted image 20251012045229.png|Soma das duas primeiras palavras]]
![[Pasted image 20251012045248.png|Soma do resultado com a última palavra]]
Então, calcula-se o complemento de 1, invertendo zeros e uns:
![[Pasted image 20251012045346.png|Complemento de 1]]
Com isso, temos um total de 16 bits um, e esse processo deverá ser realizado, também, pelo receptor, verificando se nenhum erro foi introduzido e a quantidade permanece igual a 16.

A importância da verificação se dá pela não garantia de que todos os protocolos das camadas inferiores proveem controle de erros, assim como a possibilidade de introdução quando da manipulação do segmento.

#### Edge cases
- No evento de dados não múltiplos de 16, deve-se complementar a palavra do último segmento com zeros à direita
- No caso de um dígito "vai-um" no bit mais à direita, esse deve ser adicionado ao começo (mais a direita) da palavra