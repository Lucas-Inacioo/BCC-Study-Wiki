> Modelo para a interconexão de sistemas abertos padronizado pela ISO

* Open Systems Interconnection
* Sistema aberto é aquele sistema que está apto a se comunicar com outros sistemas

## Princípios
* Uma camada deve ser criada quando houver necessidade de outro grau de abstração
* Cada camada deve executar uma função bem definida
* A função de uma camada deve ser escolhida tendo em vista a definição de protocolos padronizados internacionalmente
* Os limites de camadas devem ser escolhidos para minimizar o fluxo de informações pelas interfaces
* O número de camadas deve ser grande o bastante para que funções distintas não precisem ser desnecessariamente colocadas na mesma camada e pequeno o suficiente para que a arquitetura não se torne difícil de controlar

![[Pasted image 20251003232735.png|Camadas do modelo OSI]]
## Camadas
### Camada física
> Trata da transmissão de bits normais por um canal de transmissão

* Projeto deve garantir quando um lado enviar um bit 1, o outro lado receberá um bit 1
* Questões comuns:
	* Sinais elétricos para representar um bit 1 e um bit 0
	* Quantidade de nanosegundos que um bit deve durar
	* Transmissão simultânea nos dois sentidos ou não
### Camada de enlace de dados
> Transformar um canal de comunicação em uma linha que pareça livre de erros de transmissão

* Quadros de dados enviados são confirmados por meio de quadros de confirmação
* Outras questões tratadas envolve o controle de fluxo e, em redes de broadcast, controle de acesso ao meio
### Camada de rede
> Controla a operação da sub-rede

* Questão principal envolve o roteamento da origem até o destino
	* Rotas estáticas ou dinâmicas
* Outras questões envolvem controle de congestionamento (em conjunto com camadas superiores), qualidade de serviço e interconexão de redes
### Camada de transporte
> Permite a conexão ponta a ponta de um programa em uma máquina origem com um programa semelhante em uma máquina destino

* Diferentes serviços providos para a camada superior
	* Canal ponto a ponto livre de erros que entrega mensagens ou bytes na ordem em que foram enviados
	* Entrega de mensagens isoladas sem qualquer garantia
### Camada de sessão
> Permite o estabelecimento de sessões de comunicação entre usuários em máquinas diferentes

* A camada de sessão provê uma versão melhorada do serviço provido pela camada de transporte por meio da implementação de controle de diálogos e facilidades de sincronização
* Controle de diálogos permite que o tráfego de informações seja unidirecional ou bidirecional. Outro serviço relacionado é o gerenciamento de tokens, que são utilizados para o acesso a recursos compartilhados
* Facilidades de sincronização podem ser utilizadas na inserção de pontos de controle na transferência de arquivos longos de forma que na ocorrência de uma interrupção na transmissão, esta pode ser retomada a partir do último ponto de controle
### Camada de apresentação
> Relacionada com o significado (sintaxe e semântica) das informações transmitidas

* Exemplo: codificação dos dados em um formato pré-determinado
* Facilita o entendimento das informações em máquinas que possuem diferentes representações de dados
* Compressão de dados e a criptografia
### Camada de aplicação
> Provê um conjunto de protocolos (aplicações) frequentemente utilizados tais como transferência de arquivos, e-mail (X.400), diretório (X.500), terminais virtuais e gerência de trabalhos

## Problemas
* Modelo OSI tinha alguns problemas, levando a utilização na internet, principalmente, do modelo [[TCP IP]]
	* Momento ruim
		* [[TCP IP]] já estava sendo utilizado
	* Tecnologia ruim
		* Camadas desnecessárias
		* Ineficiência e funções repetidas entre camadas
	* Implementações ruins
		* [[TCP IP]] distribuído gratuitamente no Unix
		* Implementações lentas e pesadas
	* Políticas ruins
		* [[TCP IP]] visto como parte do universo acadêmico
		* OSI visto como criação dos "ministérios" de telecomunicações