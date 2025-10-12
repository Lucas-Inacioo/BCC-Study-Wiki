> HyperText Transfer Protocol

## WEB
Documento web (página web) é formada por um arquivo HTML base, o qual pode incluir vários objetos
- Objetos podem ser arquivo HTML, imagens JPEG, applets Java, áudio, etc
- Cada objeto é referenciado de maneira unívoca por meio de uma URL
- URL é formada pelo nome do servidor que hospeda o objeto e pelo caminho até o objeto
	- https://dcm.ffclrp.usp.br/ppgca/index.html

WEB é composta por:
- Servidor web
	- Hospeda objetos web
- Navegador (agente do usuário)
	- Interface com o usuário acima e com a “rede” abaixo
	- Implementa a interface com o usuário e o protocolo da camada de aplicação
## Definição
HTTP é um protocolo de aplicação da Web baseado na [[Modelo Cliente-Servidor|arquitetura cliente/servidor]], sendo, portanto, um protocolo que funciona à partir de requisição e resposta.
- Cliente: navegador que envia requisições, recebe respostas e mostra os objetos web
- Servidor: servidor Web que envia objetos como respostas às requisições
  ![[Pasted image 20251011015548.png|Exemplo de funcionamento do protocolo HTTP entre cliente e servidor]]
## Funcionamento
O protocolo HTTP faz uso do [[TCP IP]], para isso:
- Cliente inicia uma conexão TCP com o servidor (porta 80)
- Servidor aceita conexão TCP
- Mensagens HTTP são trocadas entre o navegador e o servidor Web
- Conexão TCP é encerrada
O servidor HTTP é um servidor stateless, isto é, informações de requisições passadas não são armazenadas, fazendo com que, ao receber requisições seguidas de um mesmo cliente por um mesmo objeto, uma nova transferência do objeto será feita.
#### Conexões não persistentes
No HTTP 1.0, as conexões são não persistentes, transferindo, no máximo, um único objeto por conexão TCP. Assim, ao requisitar uma página com 10 objetos, serão necessárias 11 requisições e 11 conexões TCP, uma para a página em si, e 10 adicionais, sendo uma para cada objeto.
#### Tempo de transmissão
Para medir o tempo de transmissão, é usual a utilização do RTT - *'round-trip time'*, que consiste no tempo que leva para um pacote ir do cliente para o servidor e então de volta ao cliente. Em geral, o tempo de transmissão de uma requisição usando conexões não persistentes é calculado como 2 RTT adicionado ao tempo de transmissão do objeto.
![[Pasted image 20251011022810.png|Diagrama de tempo para transmissão]]
#### Conexões persistentes
No HTTP 1.1, após o estabelecimento de uma conexão TCP entre um cliente e um servidor, esta conexão é mantida até a ocorrência de um timeout ou um erro. Além disso, cliente ou servidor podem encerrar a conexão.

Conexões persistentes permitem uma maior economia de tempo e memória da CPU, uma vez que menos conexões TCP precisam ser abertas e fechadas, também possibilitam enviar múltiplas requisições sem esperar cada resposta e reduzir o tráfego na rede ao trocar menos pacotes para iniciar e encerrar conexões.

Conexões persistentes são divididas em duas:
- Com pipelining
	- Cliente faz uma nova requisição somente após a requisição anterior ter sido toda recebida
	- 1 RTT para requisitar e receber cada objeto
- Sem pipelining
	- Cliente faz novas requisições independentemente das requisições anteriores terem sido recebidas
	- 1 RTT pode ser utilizado para requisitar vários objetos
	- Modo padrão do HTTP 1.1
## HTTP 1.1
### Requisição
Mensagens de requisição no HTTP 1.1 seguem um formato geral, composto por:
- Linha de requisição (comandos GET, POST, e HEAD)
	- Método da requisição
	- URL do objeto sendo requisitado
	- Versão do protocolo suportada pelo navegador
- Linhas do cabeçalho
	- **Host** especifica a máquina na qual os objetos residem
	- **User-Agent** informa acerca do navegador
	- **Connection** instrui o servidor sobre o que fazer com a conexão após o envio da resposta
	- **Accept-language** indica linguagem de preferência na recepção de um objeto caso diferentes versões do objeto estejam disponíveis
- Carriage return, line feed (indica fim da mensagem)
#### Métodos de requisição
Na linha de requisição, é estipulado qual o método da requisição que será utilizado. Este método pode ser:
##### GET
> Solicita o retorno da representação (dados) do recurso alvo da requisição
##### POST
> Solicita que o recurso alvo da requisição processe a representação (dados) contidos na requisição

Normalmente utilizado para criar novo recurso a partir dos dados da requisição
##### HEAD
> Idêntico ao GET, porém solicita o retorno apenas do cabeçalho do recurso alvo da requisição

Usado para obter metadados de um recurso alvo sem a transferência da representação do mesmo
##### PUT
> Substitui um recurso alvo da requisição pelo conjunto de dados (payload) contido no corpo da requisição

Utilizado para atualizar um recurso
##### DELETE
> Solicita a remoção da associação entre o recurso alvo e sua funcionalidade atual

Se o recurso alvo possui uma ou mais representações, estas podem ser ou não destruídas pelo servidor origem
##### CONNECT
> Solicita que o servidor alvo da requisição (servidor proxy/intermediário) crie um túnel para um dado servidor origem destino

Se bem sucedido, servidor alvo da requisição apenas repassa pacotes nas duas direções até que o túnel seja fechado
##### OPTIONS
> Usado para requisitar informações sobre as opções de comunicação disponíveis para um recurso alvo

Permite que um cliente determine as opções e/ou requisitos associados com um recurso ou as funcionalidades de um servidor, sem contanto implicar uma ação
##### TRACE
> Solicita o retorno, a nível de aplicação, da mensagem de requisição enviada

Método normalmente utilizado para testes e depuração
##### PATCH
> Solicita que as modificações descritas no corpo da requisição sejam aplicadas ao recurso alvo da requisição

Utilizado para atualizar parcialmente um recurso e, se o recurso alvo da requisição não existir, o servidor pode criar um novo recurso dependendo de seu tipo.
### Resposta
Mensagens de resposta no HTTP 1.1 seguem um formato geral, composto por:
- Linha de status (código de status do protocolo)
	- Versão do protocolo
	- Código de status
	- Mensagem de status
- Linhas do cabeçalho
	- **Date** informa data e hora em que a mensagem foi enviada
	- **Server** informa acerca do servidor web
	- **Last-modified** informa a data e hora da última modificação no objeto
	- **Content-Length** informa o tamanho do objeto em bytes
	- **Content-Type** informa o tipo do objeto
- Dados
## Cache HTTP
> Busca eliminar sempre que possível o envio de requisições/respostas
### Implementação
- Implementação no navegador (usuário)
	- Cada usuário mantém seu próprio cache
	- Desvantagem: recursos são desperdiçados dado que um mesmo objeto pode estar replicado nos repositórios dos vários usuários
- Implementação em um servidor de cache (ou servidor de proxy)
	- Vários usuários compartilham um mesmo cache
	- Vantagem: economia de recursos

Um servidor de cache é uma entidade de rede que trata as requisições dos clientes no lugar do servidor web de destino, armazenando cópias dos objetos visitados recentemente.
![[Pasted image 20251011035106.png|Visualização servidor de Proxy]]
Normalmente o servidor de cache é instalado no provedor de acesso à rede ou em uma rede local, permitindo o uso por muitos usuários e levando à diminuição no tempo de resposta para as requisições e redução do tráfego na rede. No entanto, essa abordagem pode fazer com que versões armazenadas no cache podem ficar desatualizadas.

Por isso, surge a utilização do 'get condicional' (linha de cabeçalho IfModified-Since): servidor de cache envia mensagem de get condicional para o servidor destino e este último somente retorna objeto se este tiver sido modificado após a data especificada na requisição.
## Cookies
> “pequena” string nomeada que o servidor web pode associar a um navegador

Tecnologia composta por:
- Linha de cabeçalho na mensagem HTTP de resposta
- Linha de cabeçalho na mensagem HTTP de requisição
- Arquivo cookie mantido na máquina cliente e gerenciada pelo navegador
- Base de dados no servidor Web

Um cookie pode conter até cinco campos:
- Domínio
	- Informa para quais hosts o cookie será enviado
- Caminho
	- Especifica um percurso na estrutura de diretório do servidor
- Conteúdo
	- Específico da aplicação; qualquer conteúdo
- Data de expiração
	- Especifica quando termina a validade do cookie
- Seguro
	- Indica que o navegador deve usar uma conexão segura
## HTTP 2
> Busca o uso mais eficiente dos recursos de rede e uma percepção reduzida da latência
### Limitações do HTTP 1
- Clientes HTTP/1.1 precisam usar diversas conexões para obter simultaneidade e reduzir a latência
- O HTTP/1.1 não comprime cabeçalhos de solicitação e resposta
	- Tráfego desnecessário na rede
- HTTP/1.1 não permite priorização de recursos
	- Mau uso da conexão TCP subjacente
### Características
- HTTP/2 utiliza compressão dos campos de cabeçalho e permite diversas trocas simultâneas na mesma conexão
	- Suporte à intercalação de mensagens de solicitação e resposta na mesma conexão
- Suporte à priorização de solicitações
- Amplia HTTP/1.1 sem substituí-lo
- Utiliza um mecanismo de enquadramento binário
	- Cabeçalho e dados são enquadrados e transmitidos na forma binária
	- Protocolos que utilizam o formato ASCII possuem como vantagem principal a facilidade de criar e inspecionar as mensagens
	- Mais difíceis de implementar quando do uso de informações de tamanho variável e informações opcionais
		- Problemas de desempenho e propensão a erros
	- Protocolos binários não são tão intuitivos quanto protocolo que utilizam o formato ASCII
		- Porém, geralmente possuem melhor desempenho e robustez
	- Enquadramento binário deve ser compreendido pelas entidades comunicantes, porém não é percebido pelas aplicações
		- Incompatibilidade de clientes e servidores HTTP/1.1 e HTTP/2
- Toda a comunicação é realizada sobre uma única conexão TCP
	- Conexão pode transportar quaisquer quantidades de fluxos bidirecionais
	- Um fluxo consiste em um fluxo de bytes bidirecional dentro de uma conexão em andamento, capaz de carregar uma ou mais mensagens e possuindo um identificador único, bem como informações de prioridade
	- Uma mensagem consiste na sequência completa de quadros associados logicamente a uma mensagem HTTP de requisição ou resposta
	- Um quadro consiste na menor unidade de comunicação no HTTP/2
		- Cada quadro contém um cabeçalho, contendo, entre outras informações o identificador do fluxo ao qual o quadro pertence
		- Quadros de diferentes fluxos podem ser intercalados e posteriormente ordenados por meio do identificador
		- Cada quadro transporta um tipo específico de dados
#### Enquadramento binário
No enquadramento binário, todos os quadros compartilham uma mesma estrutura de cabeçalho com tamanho fixo (9 bytes), contendo o tamanho do quadro, o tipo do quadro, flags e um identificador do fluxo.
##### Tamanho (24 bits)
> Identifica a quantidade de dados (em bytes) sendo transportados (payload)

Permite o transporte de até $2^{24}$ bytes de dados (16 MB)
##### Tipo (8 bits)
> Define o formato e a semântica do quadro

Principais tipos de quadros:
- DATA
	- Usado para o transporte do corpo das mensagens HTTP
- HEADERS
	- Usado para informar os campos de cabeçalho de um fluxo
- PRIORITY
	- Usado para informar a prioridade de um fluxo
- RST_STREAM
	- Usado para informar o término de um fluxo Redes de Computadores
- SETTINGS
	- Usado para informar parâmetros de configuração da conexão
- PUSH_PROMISE
	- Usado para sinalizar uma promessa de servir (prover) um determinado recurso
- GOAWAY
	- Usado para solicitar a interrupção da criação de novos fluxos para a conexão
- WINDOW_UPDATE
	- Usado para implementar controle de fluxo da conexão
##### Flags (8 bits)
>Indica flags booleanos específicos para cada tipo de quadro
##### Reservado (1 bit)
Sempre definido como 0
##### Identificador de fluxo (31 bits)
> Identifica unicamente cada fluxo HTTP/2
### Multiplexação requisição/resposta
No HTTP 1.1, sempre que um cliente precisa melhorar o desempenho da comunicação com o servidor há a necessidade de criar múltiplas conexões TCP. Isso ocorre devido ao HTTP 1.1 garantir que apenas uma resposta pode ser enviada por vez em uma dada conexão, o que causa um uso ineficiente da conexão e o efeito bloqueio de cabeça de fila (head-of-line).

O efeito head-of-line ocorre quando uma fila de pacotes é atrasada devido ao primeiro item da fila. No contexto HTTP 1.1, isso se dá pela utilização de 100% das conexões TCP paralelas permitidas, fazendo com que demais requisições necessitem aguardar a finalização de conexões existentes para poderem iniciar.

No HTTP/2 esses problemas são resolvidos por meio da multiplexação das requisições e das respostas, permitindo a quebra de uma mensagem HTTP em quadros independentes e capazes de serem intercalados e reordenados ao final.

![[Pasted image 20251011175059.png|Diagrama multiplexação]]
Esse modelo capacita que uma mesma conexão TCP seja utilizada para a entrega de múltiplas requisições e respostas em parelelo, intercalando múltiplas requisições sem nenhum bloqueio e múltiplas respostas sem nenhum bloqueio.

HTTP/1.1 possuía alguns subterfúgios usados como forma de tentar melhorar a comunicação cliente-servidor, que foram então removidos, como:
- Concatenação de arquivos
	- Junção de múltiplos arquivos javascript em um único grande arquivo
- Spriting
	- Junção de várias pequenas imagens em uma grande imagem para facilitar o transporte
- Sharding
	- Divisão de um conteúdo/serviço em diferentes hospedeiros para aumentar o número máximo de conexões ativas simultaneamente

Com a divisão de mensagens HTTP em múltiplos quadros, e devido à sua multiplexação com quadros de outras mensagens, surge a possibilidade de priorização na intercalação e entrega dos quadros.

Para priorização, cada fluxo no HTTP/2 pode possuir pesos e dependências associados, no qual cada fluxo pode receber um peso entre 1 e 256, com 1 sendo a menor prioridade e 256 a maior. Já com relação à dependência, cada fluxo pode receber uma dependência explícita de outro fluxo, criando uma relação fluxo dependente/fluxo pai.

A alocação de recursos entre fluxos deve priorizar o fluxo pai antes de servir os fluxos filhos e, ao tratar de fluxos irmãos, a priorização deve respeitar uma distribuição proporcional aos seus respectivos pesos. Com isso, então, o servidor irá utilizar a informação para alocar recursos de modo a garantir, preferencialmente, a entrega de respostas de acordo com o definido pelo cliente, não sendo, porém, um requisito.

A multiplexação permite uma melhor utilização da conexão TCP, que visa a transferência de grandes quantidades de dados ao longo do tempo, o que não ocorre usualmente nas transferências HTTP, que são curtas e rápidas. Por isso, a reutilização de uma mesma conexão TCP faz um uso mais eficiente da mesma, além de reduzir a sobrecarga associada a múltiplas conexões.

### Controle de fluxo
> Utilizado pelo HTTP para evitar que um emissor sobrecarregue um receptor com dados que este não seja capaz de processar

Por exemplo, caso um cliente solicite a transmissão prioritária de um fluxo de vídeo grande, mas por alguma razão o usuário interrompe (pausa) a transmissão, este cliente poderia querer interromper a transmissão para evitar o armazenamento desnecessário dos dados.

HTTP/2 provê um conjunto de princípios básicos que podem ser utilizados por uma aplicação (e.g., navegador) para a implementação do controle de fluxo, mas o protocolo em si não implementa nenhum algoritmo em particular.

Princípios:
- Controle de fluxo é direcional
	- Cada receptor pode definir qualquer tamanho de janela para cada fluxo individualmente e para a conexão como um todo
- Controle de fluxo é baseado em créditos
	- Receptor anuncia o tamanho da janela inicial para a conexão como um todo e para cada um de seus fluxos
	- Tamanho da janela é reduzido a cada quadro de dados enviado pelo emissor
		- Quadro do tipo DATA
	- Tamanho da janela é incrementado a cada quadro de atualização enviado pelo receptor
		- Quadro do tipo WINDOW_UPDATE
- Controle de fluxo é ponto a ponto (hop-by-hop) e não fim a fim (end-to-end)
	- Cada elemento intermediário pode utilizar seus próprios critérios e mecanismos para implementar o controle de fluxo
### Server push
> Permite que o servidor envie múltiplas respostas para uma única requisição

Uma aplicação típica da web consiste de dezenas de recursos, os quais são descobertos pelo cliente por meio do processamento de um documento (HTML) base enviado pelo servidor. Quando em um cliente HTTP/1.1, faz-se necessário a requisição explicita de cada um dos recursos pelo cliente ou a concatenação de recursos em um único arquivo que será quebrado pelo cliente posteriormente, esta segunda prática é chamada resource inlining.

No HTTP/2, para evitar essa necessidade, há a introdução do server push, permitindo que o servidor se antecipe e envie um conjunto de recursos associados sem que o cliente tenha que solicitá-los, dessa forma, reduzindo a latência adicional dessas chamadas.

Todos os fluxos de push são iniciados pelo envio pelo servidor de quadros do tipo PUSH_PROMISE, que são enviados antes da resposta, isto é, quadros do tipo DATA, sinalizam que o servidor tem a intenção de enviar determinados recursos, dessa forma evitando que o cliente crie e envie novas requisições para recuperar tais dados associados.

A utilização de server push agiliza a recuperação dos recursos, mas também permite a esses recursos:
- Armazenamento em cache pelo cliente
- Utilização por diferentes páginas
- Multiplexação com outros recursos
- Priorização pelo servidor
- Recusa pelo cliente
![[Pasted image 20251011201531.png|Diagrama server push]]
### Compressão de cabeçalho
Cada transferência HTTP envolve o transporte de um conjunto de cabeçalhos, os quais descrevem o recurso transferido e suas respectivas propriedades. No HTTP/1.1, os cabeçalhos são sempre enviados como texto simples.

Assim como no HTTP/1.1, um campo de cabeçalho no HTTP/2 consiste de um nome (identificador) com um ou mais valores associados e serão utilizados em requisições, respostas e server pushs.

Para reduzir a carga associada aos cabeçalhos e melhorar o desempenho da comunicação, o HTTP/2 comprime os cabeçalhos de uma mensagem usando o formato de compressão HPACK
#### HPACK
Utiliza as seguintes técnicas:
- Dicionário estático
	- Formado por campos de cabeçalho predefinidos que toda conexão HTTP/2 pode utilizar
- Dicionário dinâmico
	- Formado pelos campos de cabeçalho que estão efetivamente sendo utilizados na conexão
	- Inicialmente o dicionário encontra-se vazio, mas vai sendo preenchido na medida em que os campos de cabeçalho aparecem nas mensagens trocadas
	- Possui tamanho limitado (FIFO)
- Codificação Huffman (estática)
	- Método de codificação simples utilizado para comprimir o tamanho de cada string
	- Permite que os valores individuais ainda não vistos sejam comprimidos quando transferidos
- O dicionário dinâmico de valores transferidos anteriormente (mantido pelo cliente e pelo servidor) substitui a codificação de valores duplicados por meio da transferência apenas dos índices do dicionário, ao invés de todo o conteúdo
- Índices são usados pela entidade receptora da mensagem para indexar seu dicionário dinâmico e reconstruir eficientemente as chaves e os valores de todo o cabeçalho
![[Pasted image 20251011203713.png|Exemplo de compressão de cabeçalho]]
## HTTP e correio eletrônico
O protocolo HTTP pode ser utilizado para permitir o acesso a mensagens de correio eletrônico pela Web, através de webmails. Para isto, o navegador age como cliente de e-mail, realizando o envio da mensagem do cliente de e-mail para o servidor webmail por meio do HTTP, além de também recuperar a mensagem do servidor webmail por meio do HTTP. Por fim, há o envio da mensagem do servidor SMTP origem para o servidor SMTP destino por meio do SMTP.

A implementação de um webmail tipicamente combina a aplicação de webmail em execução em um servidor de aplicação a servidores SMTP e IMAP, que possibilitam o envio e receptação de mensagem de e-mail e o gerenciamento das mensagens.

Normalmente uma base de dados é utilizada de forma compartilhada entre a aplicação de webmail e os servidores SMTP e IMAP.

![[Pasted image 20251012005105.png|Comunicação WEB para correio eletrônico]]