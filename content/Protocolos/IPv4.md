Três componentes principais:
- Protocolo de rede (IP)
- Protocolos de roteamento
- Protocolo para a troca de informações (ICMP)

Formato:
- Versão (4 bits)
- Comprimento do cabeçalho (4 bits)
- Tipo de serviço (TOS) (8 bits)
- Comprimento do datagrama (16 bits)
- Identificador, flags, e deslocamento de fragmentação (32 bits)
- Tempo de vida (TTL) (8 bits)
- Soma de verificação do cabeçalho (16 bits)
- Protocolo da camada superior (8 bits)
- Campo flags (3 bits)
	- Segundo bit (Don´t Fragment – DF): usado para indicar que o datagrama não deve ser fragmentado
	- Usado no processo de descoberta da MTU do caminho
		- Maior pacote que pode atravessar um caminho sem ser fragmentado
	- Terceiro bit (More Fragments – MF): usado para indicar que há mais fragmentos a caminho
- Deslocamento de fragmento informa a que ponto do datagrama atual o fragmento pertence
	- Com exceção do último fragmento, a quantidade de dados em cada fragmento deve ser múltiplo de 8 (bytes)
	- Como são 13 bits, existem no máximo 8K fragmentos

Por que há a verificação de erro tanto na camada de transporte quanto na camada de rede?
- TCP/UDP e IP não precisam pertencer à mesma pilha de protocolos
- TCP pode utilizar outro protocolo da camada de rede
- IP pode carregar dados que não serão repassados ao TCP/UDP
## Fragmentação e remontagem
- Cada rede ou enlace impõe um tamanho máximo a seus pacotes
	- O que acontece quando o tamanho do datagrama é superior ao MTU?
		- Pacote é descartado
		- Pacote é fragmentado
	- Duas abordagens para a remontagem:
		- Fragmentação transparente
			- Todos os fragmentos são encaminhados para um mesmo roteador de saída onde as partes são recombinadas
		- Fragmentação não transparente
			- Cada fragmento é tratado como se fosse o datagrama original, sendo então encaminhado para o hospedeiro destino
			- Abordagem utilizada pelo protocolo IP
## Endereçamento
> Endereço IPV4 é um identificador de 32 bits que identifica uma interface de uma máquina (host ou roteador) conectada à Internet

- Possui duas partes:
	- Parte que identifica a rede
		- bits de mais alta ordem
	- Parte que identifica o hospedeiro na rede
		- bits de mais baixa ordem
- Subrede
	- Subdivisão de uma rede
	- Conjunto de interfaces cuja parte do endereço da rede é a mesma
	- Para implementar a divisão em sub-redes, o roteador principal precisa de uma máscara de sub-rede
		- Indica a divisão entre a rede + sub-rede e o host
		- Fora da rede a divisão em sub-redes não é visível
			- 255.255.255.0/24
			- /24 é a máscara
	- Classless InterDomain Routing (CIDR)
		- Generalização do conceito de endereçamento de sub-rede
		- Parte do endereço que identifica a rede possui tamanho arbitrário
		- Formato do endereço: a.b.c.d/x, onde x é o número de bits que identifica a rede
		- ![[Pasted image 20251125222114.png|CIDR]]
- Como um hospedeiro consegue um endereço IP?
	- Configuração manual pelo administrador da rede
	- Dynamic Host Configuration Protocol (DHCP)
		- Permite que um hospedeiro obtenha um endereço IP automaticamente de um servidor
		- Uso em redes móveis
- Como uma rede obtém a parte da rede de seu endereço IP?
	- provedor de acesso aloca parte de seu espaço de endereçamento
	- ![[Pasted image 20251125222243.png|Rede]]
- Como um provedor de acesso obtém um bloco de endereços?
	- Internet Corporation for Assigned Names and Numbers (ICANN)
	- Autoridade global sem fins lucrativos que gerencia o espaço de endereços e aloca blocos de endereços para os provedores de acesso
- Cada equipamento conectado a Internet deve ter seu próprio endereço IP
	- Problema com a formação de pequenas redes empresariais e domésticas em função da escassez de endereços IP
	- Network Address Translation (NAT)
		- Atribuir a cada empresa (usuário doméstico) um único endereço IP
		- Dentro da empresa todo computador possui um endereço exclusivo usado para roteamento do tráfego interno
		- Quando um pacote sai da empresa para o provedor, ocorre uma conversão de endereço
		- ![[Pasted image 20251125222616.png|Tradução NAT]]
		- NAT viola o modelo arquitetônico do IP, que estabelece que todo endereço IP deve identificar de forma exclusiva uma única máquina em todo o mundo
			- Com o NAT, milhares de máquinas usam o endereço 10.0.0.1, por exemplo
		- NAT fere o modelo de conectividade ponto a ponto da Internet (qualquer host pode enviar um pacote para outro a qualquer momento)
		- NAT faz a Internet mudar suas características de rede sem conexão para uma espécie de rede orientada a conexões
			- Roteador NAT deve manter informações (mapeamento) de cada conexão que passa por ele