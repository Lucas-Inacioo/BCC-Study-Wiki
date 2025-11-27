![[Pasted image 20251125211342.png|Estrutura de um roteador]]
## Processador de roteamento
> Executa as funções do plano de controle e gerenciamento de rede

Em roteadores tradicionais, o processador de roteamento executa os protocolos de roteamento, mantém as tabelas de roteamento e as informações do estado de enlace e computa a tabela de repasse para o roteador.

Por outro lado, em roteadores SDN, o processador de roteamento é responsável por se comunicar com o controlador remoto para receber a tabela de repasse computada pelo controlador remoto e disponibilizar essa informação nas portas de entrada do roteador.
## Portas de Entrada
> Realizam funções das camadas física e de enlace associadas a um dado enlace de entrada do roteador

- Funções principais:
  - Implementam as camadas física e de enlace do enlace de entrada.
  - Fazem a busca na tabela de repasse e encaminham pacotes.
  - Encaminham pacotes de controle ao processador de roteamento.
- Após a definição da porta de saída de um pacote, este pode ser repassado por meio do elemento de comutação
	- Meio por meio do qual pacotes são comutados (repassados) de uma porta de entrada para uma porta de saída
		- Comutação por memória
			- CPU como processador de roteamento
			- Portas de entrada e saída funcionavam como dispositivos normais de entrada e saída de um SO
		- Comutação por barramento
			- Portas de entrada transferem um pacote para uma porta de saída por meio de um barramento compartilhado sem a intervenção do processador de roteamento
			- Como o barramento é compartilhado, somente um pacote por vez pode ser transferido por meio do barramento
			- Largura de banda de comutação limitada pela velocidade do barramento
		- Comutação por rede de interconexão
			- Técnica utilizada para vencer a limitação imposta pelo uso de um barramento único compartilhado
			- Um comutador do tipo rede de interconexão (crossbar) é uma rede de barramentos que interconectam N portas de entrada a N portas de saída
			- Pacote que chega a uma porta de entrada percorre barramento horizontal até interceptar o barramento vertical que conecte à porta de saída desejada
			- Se barramento vertical estiver ocupado então pacote ficará bloqueado na fila da porta de entrada até que o barramento vertical desejado seja liberado
	- ![[Pasted image 20251125212807.png|Comutação]]
## Portas de saída
> Pegam os pacotes que foram armazenados na memória (buffer) da porta de saída e os transmite por meio do enlace de saída
## Fila
Considerando-se que as taxas das linhas de entrada e saída sejam idênticas e que o elemento de comutação não seja suficientemente veloz para transmitir sem atrasos todos os pacotes recebidos
- Podem ocorrer filas nas portas de entrada
- Fenômeno do bloqueio de cabeça de fila (head-of-theline (HOL) blocking)
	- Primeiro elemento da fila quer ir para um espaço ocupado e bloqueia outros na fila que querem ir para um espaço livre
- Se não houver memória suficiente para armazenar um pacote que está chegando, este pacote pode ser descartado (descarte do final da fila) ou algum outro pacote já armazenado na fila pode também ser descartado
## Tamanho do buffer
Quanto buffer seria suficiente para armazenar os pacotes em um roteador?
- Buffer muito grande
	- Desperdício de memória
- Buffer muito pequeno
	- Descarte desnecessário de pacotes
- Estudos recentes: $𝐵 = 𝑅𝑇𝑇 * \frac{c}{\sqrt{N}}$
	- N = quantidade de fluxos independentes
- Aumentar o buffer leva a filas maiores, o que pode ser indesejado na aplicação
## Escalonamento de pacotes
> Tem por objetivo determinar a ordem com que pacotes enfileirados são transmitidos por um enlace de saída
- FIFO
	- Seleciona pacotes para transmissão pelo enlace na ordem em que eles chegaram na fila do enlace
- Prioritário
	- Pacotes que chegam ao enlace são classificados em classes de prioridade, cada classe com uma fila
	- Seleciona pacotes para transmissão com base na classe de prioridade mais alta cuja fila não esteja vazia
	- Seleção de pacotes de mesma prioridade é FIFO
- Varredura cíclica 
	- Pacotes que chegam ao enlace também são classificados em classes de prioridade, cada qual com sua própria fila
	- Seleciona pacotes para transmissão alternando as diferentes classes de prioridade, desde que as filas associadas não estejam vazias
	- Forma generalizada da varredura é o enfileiramento justo ponderado
		- Cada classe pode receber uma quantidade de serviço diferenciado
		- Classe recebe fração do tempo de acordo com número de pacotes enfileirados
## Repasse generalizado
Repasse baseado no destino pode ser caracterizado em duas etapas:
- Pesquisar endereço IP destino (combinação)
- Enviar pacote por meio do elemento de computação para a porta de saída (ação)

Já o repasse generalizado consiste de um paradigma “combinação mais ação”, onde a combinação pode ocorrer usando-se múltiplos campos de cabeçalhos associados a diferentes protocolos, potencialmente localizados em diferentes camadas da pilha de protocolos

No repasse generalizado, uma tabela de combinação mais ação generaliza a noção da tabela de repasse baseada em destino vista anteriormente. Os [[Roteador|roteadores]] (dispositivos de repasse) são agora vistos como comutadores de pacotes

A ação pode incluir:
- Repassar o pacote para uma ou mais portas de saída
- Carregar pacotes de balanceamento de carga entre múltiplas interfaces de saída que levam a um serviço
- Reescrever os valores dos cabeçalhos
- Bloquear/descartar intencionalmente um pacote (ex: firewall)
- Enviar um pacote a um serviço especial para ações e processamento adicionais
#### OpenFlow
> Protocolo padronizado pela Open Networking Foundation (ONF), uma organização dedicada à promoção e adoção da chamada Software-Defined Networking (SDN), que introduziu a ideia dos controladores e abstração do repasse de combinação mais ação

Cada linha da tabela de combinação mais ação, chamada de tabela de fluxo, inclui:
- Um conjunto de valores do campo de cabeçalho com o qual o pacote que chega será combinado
	- Pacote que não corresponda a nenhuma linha da tabela de fluxo pode ser descartado ou enviado ao controlador remoto para ser reprocessado
- Um conjunto de contadores que são atualizados à medida em que os pacotes são combinados com linhas da tabela de fluxo
	- Contadores podem incluir o número de pacotes combinados com aquela linha da tabela e o tempo desde a última combinação
- Um conjunto de ações a serem tomadas quando um pacote combina com uma linha da tabela de fluxo
	- Ações incluem o repasse do pacote para uma determinada porta de saída, o descarte do pacote, realizar múltiplas cópias do pacote e enviá-las por múltiplas portas de saída e reescrita de determinados campos de cabeçalho

A abstração da combinação do OpenFlow permite que a combinação se baseie em campos selecionados de três camadas de cabeçalhos de protocolos:
![[Pasted image 20251126090921.png|Combinação]]
As linhas da tabela podem conter curingas, dessa forma um endereço IP 128.119.\*.\* em uma tabela de fluxo combinará com qualquer endereço IP cujos 16 primeiros bits sejam 128.119

Cada linha da tabela de fluxo também possui uma prioridade associada. Se um pacote pode ser combinado com múltiplas linhas da tabela de fluxo, a combinação selecionada será aquela da linha de maior prioridade que combinar com o pacote

![[Pasted image 20251126091140.png|Exemplo de rede de combinação]]
![[Pasted image 20251126091314.png|Exemplo de tabela de fluxo]]
Considerando a tabela e a rede acima, pacotes de h5 ou h6 destinados para h3 ou h4 devem ser repassados de s3 para s1 e de s1 para s2
## Roteamento
A tabela de repasse (no caso do repasse baseado no destino) e a tabela de fluxo (no caso do repasse generalizado) são os principais elementos a ligar os planos de dados e de controle da camada de rede

Tabelas especificam o comportamento de repasse do plano de dados local de um roteador, indo além de apenas repasse no caso do repasse generalizado.

As tabelas de repasse e de fluxo são calculadas mantidas e instaladas por meio de duas abordagens:
- Controle por roteador
	- Um algoritmo de roteamento é executado em todos os roteadores
	- Neste caso, tanto a função de repasse quanto a função de roteamento estão contidas em cada roteador
- Controle logicamente centralizado
	- Um controlador logicamente centralizado calcula e distribui as tabelas de repasse a serem usadas por todos os roteadores
	- O controlador interage com um agente de controle (Control Agent – CA) em cada um dos roteadores usando um protocolo claramente definido para configurar e gerenciar a tabela de fluxo do roteador

Normalmente um hospedeiro está diretamente associado a um roteador default
- Quando hospedeiro emite um pacote, este é encaminhado para o roteador default
- Também conhecido como:
	- Roteador origem para o hospedeiro origem
	- Roteador destino para o hospedeiro destino

Objetivo de um protocolo de roteamento:
- Dado um conjunto de roteadores, com enlaces conectando estes roteadores, encontrar o melhor caminho entre um roteador origem e um roteador destino
- Normalmente significa o caminho com o menor custo
- Normalmente, formulado como um problema de grafos
	- Nós do grafo são os roteadores
	- Um vértice do grafo representa um enlace físico conectando dois roteadores
	- Custo do enlace pode ser o atraso, custo monetário, nível de congestionamento

Classificação dos algoritmos:
- Algoritmo de roteamento centralizado (algoritmos de estado de enlace)
	- Calculam o caminho de menor custo entre um roteador origem e um roteador destino usando um conhecimento completo (global) da rede
	- Roteadores possuem um conhecimento completo da topologia da rede, incluindo os custos associados aos enlaces
	- Pode ser executado em um único local ou replicado em vários locais
- Algoritmo de roteamento descentralizado (algoritmos de vetor de distância)
	- Cálculo do menor custo é feito de forma iterativa e distribuída
	- Roteadores conhecem os vizinhos
	- Processo iterativo envolvendo a troca de informações entre vizinhos
- Algoritmos de roteamento estático
	- Rotas se alteram lentamente
- Algoritmos de roteamento dinâmico
	- Rotas se alteram rapidamente
### Algoritmos de Roteamento
#### Algoritmo de estado de enlace
- Topologia da rede e custos dos enlaces são conhecidos
- Cada nó envia para todos os demais nós informações sobre a identidade e custos dos seus enlaces
- Cálculo do caminho de menor custo do nó para todos os demais nós resulta na tabela de repasse para aquele nó
- Algoritmo de Dijsktra
	- Escolher nó com menor custo não explorado até então
	- Tentar expandir e substituir todos os custos atuais
	- Repetir para todos os nós
	- ![[Pasted image 20251126094500.png|Exemplo algoritmo de Dijsktra]]
#### Algoritmo de vetor de distância
- Algoritmo distribuído
	- Cada nó apenas se comunica com os vizinhos diretamente conectados
	- Nó recebe informação de vizinho, realiza cálculo e repassa informação para o vizinho
- Tabela de distância
	- Cada nó possui sua tabela de distância
	- Tabela possui uma linha para cada destino possível
	- Tabela possui uma coluna para cada vizinho diretamente conectado
	- $D^X(Y,Z)$ = Distância de X para Y via Z como próximo salto
	- ![[Pasted image 20251126100424.png|Algoritmo de vetor de distância]]
	- Cada nó x mantém os dados de roteamento obtidos:
		- Para cada vizinho v, o custo c(x,v)
		- O vetor de distâncias do nó x
		- Os vetores de distância de seus vizinhos
		- ![[Pasted image 20251126100619.png|Tabela de roteamento]]
	- Espera por mudanças no próprio custo do enlace até o vizinho ou recepção de um vetor de distância do vizinho
	- Recalcula a tabela de distância
	- Se caminho de menor custo para qualquer destino sofreu alteração, informar vizinhos
### Roteamento hierárquico
Roteamento até então considerou:
- Todos os roteadores são idênticos
- Rede como parte de uma única organização

Problemas:
- Escala
	- Com milhões de destinos, custos relativos ao cálculo, armazenamento e à comunicação das informações para a tabela de roteamento tornam-se proibitivos
- Administrativos
	- Internet é uma rede de redes
	- Cada organização pode controlar a forma com que o roteamento é feito dentro de sua rede

Solução:
- Agregar roteadores em regiões chamadas de sistemas autônomos
	- Cada AS consistindo em um grupo de roteadores sob o mesmo controle administrativo
	- Roteadores em um mesmo AS rodam o mesmo algoritmo de roteamento
		- Intra-AS
	- Roteadores em diferentes ASs podem rodar diferentes protocolos de roteamento
- Uso de roteadores de borda (gateways)
	- Rodam protocolo de roteamento intra-AS com os outros roteadores no AS
	- São também responsáveis pelo roteamento para destinos fora do AS
		- Rodam protocolo de roteamento inter-AS com os outros roteadores de borda
- Para um roteador que está dentro de um AS rotear um pacote até um destino que está fora do AS
	- Trivial se AS tiver somente um roteador de borda
	- Se tiver mais de um
		- Precisa saber quais destinos podem ser alcançados vias ASs vizinhos
		- AS precisa propagar esta informação para todos os seus roteadores internos, de modo que cada roteador possa configurar sua tabela de repasse para manipular destinos externos ao AS
- ![[Pasted image 20251126104012.png|Roteadores de borda com rotas intra/inter]]
### Roteamento na internet
- Protocolos de roteamento intra-AS (protocolos de roteadores internos)
	- Routing Information Protocol ([[RIP]])
	- Open Shortest Path First ([[OSPF]])
- Protocolo de roteamento inter-AS
	- Border Gateway Protocol ([[BGP]])
## Arquitetura SDN
Quatro características podem ser identificadas:
- Repasse baseado em fluxo
	- Repasse de pacotes por comutadores controlados por SDN pode se basear em diversos valores de campos nos cabeçalhos das camadas de transporte, rede ou enlace
	- As regras de repasse de pacotes são especificadas na tabela de fluxo do comutador, sendo função do plano de controle SDN calcular, gerenciar e instalar linhas na tabela de fluxo dos comutadores da rede
- Separação do plano de dados e plano de controle
	- Plano de dados é composto pelos comutadores (dispositivos de repasse que executam as regras de combinação mais ação contidas em suas tabelas de fluxo).
	- Plano de controle é composto por servidores e software que determinam e gerenciam as tabelas de fluxo dos comutadores.
- Funções de controle de rede externas aos comutadores do plano de dados
	- Plano de controle de dados é implementado por software e executado em servidores distintos e remotos em relação aos comutadores da rede
	- Plano de controle formado por um controlador SDN (sistema operacional de rede) e um conjunto de aplicações de controle de rede
- Uma rede programável
	- A rede é programável por meio das aplicações de controle de rede que rodam no plano de controle

![[Pasted image 20251126151118.png|Estrutura arquitetura SDN]]
### Plano de controle SDN
- Controlador SDN
	- Camada de comunicação
		- Provê suporte para a comunicação entre o controlador SDN e os dispositivos de rede controlados
	- Camada de gerenciamento de estado em âmbito de rede
		- As decisões finais tomadas pelo plano de controle SDN exigem informações atualizadas sobre o estado da rede
	- Interface com a camada de aplicação de controle de rede
		- O controlador SDN interage com as aplicações de controle por meio de sua interface "northbound"
		- Interface (API) permite que as aplicações de controle de rede leia/gravem o estado da rede e as tabelas de fluxo na camada de gerenciamento de estado
- Aplicações de controle de rede SDN