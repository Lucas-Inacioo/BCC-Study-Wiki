> Transporta pacotes de um hospedeiro origem para um hospedeiro destino

Pode ser decomposta em duas partes que interagem entre si:
- Plano de dados (função de repasse)
- Plano de controle (função de roteamento)

## Funções
A camada de rede tem três funções fundamentais: repasse, roteamento e estabelecimento de conexão.
### Repasse
> Encaminhamento de pacotes das portas de entrada de um [[Roteador]] para uma porta de saída por meio de tabelas de repasse

Em princípio, um pacote também poderia ser impedido de sair do [[Roteador]] (descartado) ou até mesmo duplicado e enviado por meio de múltiplas portas.
### Roteamento
> Definição da rota a ser seguida por um pacote para ir de um hospedeiro origem até um hospedeiro destino fazendo uso de algoritmos de roteamento
### Estabelecimento de conexão
> Algumas redes requerem o estabelecimento de uma conexão entre os hospedeiros antes que estes possam trocar pacotes de dados
## Repasse e roteamento
Cada [[Roteador]] possui uma tabela de repasse, [[Roteador]] repassa um pacote examinando o valor de um campo no cabeçalho do pacote que está chegando e utilizando este valor como índice da tabela de repasse.

As tabelas de repasse são normalmente calculadas por meio de algoritmos de roteamento e servem de interface de interação entre os planos de controle e dados.
![[Pasted image 20251125205841.png|Algoritmos de roteamento]]
Tradicionalmente, um algoritmo de roteamento é executado localmente em cada [[Roteador]] e ambas as funções estão contidas no [[Roteador]]. De forma alternativa, um controlador remoto, fisicamente independente, computa e distribui as tabelas de repasse que serão usadas por todos os [[Roteador|roteadores]].
## Modelo de serviço de rede
> Define as características do transferência de dados fim a fim entre os hospedeiros origem e destinatário

Camada de rede pode prover diferentes tipos de serviços:
### Entrega garantida
> Serviço assegura que mais cedo ou mais tarde um pacote enviado por um hospedeiro origem chegará ao hospedeiro destinatário
### Entrega garantida com atraso limitado
> Serviço assegura não somente a entrega de um pacote, mas também a entrega com um atraso hospedeiro a hospedeiro limitado e especificado
### Entrega de pacotes na ordem
> Serviço garante que pacotes chegarão ao seu destino na ordem que foram enviados
### Largura de banda mínima garantida
> Serviço garante que contanto que um hospedeiro remetente transmita pacotes abaixo de uma taxa especificada (em bits/s), estes chegarão ao seu destino
### Segurança
> Serviço que garante a confidencialidade dos dados transmitidos por meio do ciframento dos dados no hospedeiro origem e o deciframento dos dados no hospedeiro destino
### Melhor esforço
> Serviço não garante a entrega final dos pacotes e, mesmo quando estes são entregues, serviço não garante que os pacotes foram recebidos na ordem em que foram enviados (modelo da internet)
## Redes de circuitos virtuais
> Modelo análogo a um serviço orientado a conexão

As conexões da camada de rede são chamadas de circuitos virtuais, com um circuito virtual devendo ser estabelecido antes da troca de dados entre os hospedeiros.

Um circuito virtual consiste de:
- Um caminho entre hospedeiros origem e destino
- Números de circuitos virtuais, um número para cada enlace ao longo do caminho
- Registros na tabela de repasse de cada [[Roteador]]
![[Pasted image 20251125210816.png|Circuito virtual]]
## Redes de datagramas
> Modelo análogo a um serviço sem conexão

Modelo bastante simples que favorece a interconexão de redes que utilizam tecnologias de camada de enlace muito diferentes, sendo o utilizado na internet.

[[Roteador|Roteadores]] repassam pacotes utilizando principalmente o endereço de destino do pacote, fazendo com que pacotes trocados entre os mesmos hospedeiros de origem e destino possam seguir caminhos diferentes.

A tabela de repasse não possui uma entrada para cada possível destino, utiliza-se da regra de concordância do prefixo mais longo. Isto é, o [[Roteador]] compara um prefixo do endereço de destino do pacote com os registros da tabela, se houver uma concordância de prefixos, [[Roteador]] repassa o pacote para o enlace de saída associado ao prefixo.
## Gerenciamento de rede
> Oferecimento, a integração e a coordenação de elementos de hardware, software e humanos, para monitorar, testar, consultar, configurar, analisar, avaliar e controlar os recursos da rede, e de elementos, para satisfazer às exigências operacionais, de desempenho e de qualidade de serviço em tempo real a um custo razoável
- Controlador/servidor gerenciador
	- Aplicação que em geral tem um gerente de rede (ser humano) no controle e que é executada em uma estação central de gerência de rede
- Dispositivo gerenciado
	- Equipamento de rede (incluindo software) que reside em uma rede gerenciada
- Dados
	- Cada dispositivo gerenciado possui um conjunto de dados que representam o estado do dispositivo

Simple Network Management Protocol (SNMP)
- Transferência de informações entre uma entidade gerenciadora e um agente
- Modo de utilização mais comum é o modo requisição/resposta
	- Entidade gerenciadora envia uma requisição a um agente, que a recebe, realiza uma ação e envia uma resposta à requisição
	- Normalmente a requisição é usada para consultar (recuperar) ou modificar (definir) valores de objetos MIB associados a um dispositivo gerenciado
		- Management Information Base - MIB
		- Banco virtual de informações que guarda objetos gerenciados cujos valores, coletivamente, refletem o "estado" atual da rede
- Outra utilização comum é o modo trap
	- Agente envia uma mensagem não solicitada à entidade gerenciadora
	- Utilizadas para notificar situações excepcionais
- SNMP define sete tipos de mensagens (conhecidas genericamente como PDUs)
	- 4 requisição (gets)
	- 1 definição (set)
	- 1 resposta (response)
	- 1 notificação (trap)