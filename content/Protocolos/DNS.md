> Domain Name System

Hosts e roteadores da Internet utilizam um endereço IP, com 32 ou 128 bits, como forma de endereçar datagramas, e nomes (strings) para serem utilizados por pessoas, o DNS surge como uma forma de mapear os nomes e os endereços.

O DNS consiste em uma base de dados distribuída e hierárquica implementada por meio de vários servidores, isto é, nenhum servidor possui todas as informações. Além disso, o DNS é um protocolo de aplicação em que hospedeiros, roteadores e servidores de nome utilizam para fazer solicitações à base de dados distribuída.
## Serviços do DNS
- Serviço de mapeamento de nomes para endereços IP
	- Mapeamento de somehost.com para 123.34.56.89
- Serviço de apelidos para máquinas e servidores de e-mail
	- Taurus1.central.enterprise.com (nome canônico) pode ter como apelidos www.enterprise.com e enterprise.com
- Serviço de distribuição de carga
	- Serviço utilizado na distribuição de carga entre servidores replicados de grandes portais
		- Cada servidor executa em uma máquina diferente
	- Conjunto de endereços IPs associados com um único nome
		- Quando solicitado, DNS retorna conjunto de nomes
## Características
O DNS ser um sistema distribuído é um ponto crucial no seu funcionamento pois, dessa forma, não se tem um único ponto de falhas, evita-se um grande volume de tráfego para um único ponto e uma base de dados distante da maior parte dos sistemas, além de facilitar a manutenção.
### Classes de servidores de nomes
Existem quatro classes de servidores:
- Servidor raiz (root)
- Servidor de domínio (TLD)
- Servidor autorizado
- Servidor local
#### Servidor de nomes raiz
> Elemento de mais alto nível na hierarquia DNS

Possui informações sobre domínios de alto nível, tais como com, org, net, e domínios de cada país, tais como br, fr, nl, jp, sendo contatado por um servidor de nomes local, quando este é incapaz de fazer um mapeamento.
#### Servidor de domínio
Possui informações sobre os servidores oficiais associados a um domínio de alto nível e/ou informações sobre subdomínios associados, sendo também chamado de Top-Level Domain (TLD) Server.
#### Servidor oficial ou autoritativo
Toda organização com máquinas publicamente visíveis na Internet deve prover registros que mapeiam os nomes destas máquinas para endereços IP, com o servidor DNS oficial mantendo estes registros
#### Servidor DNS local:
Em princípio não pertence à hierarquia de servidores DNS, embora seja um elemento central para o funcionamento do serviço. Todo provedor de acesso (e.g., universidade, departamento, etc) possui um servidor DNS local, chamado de servidor de nomes padrão ou proxy.

Quando uma máquina faz uma solicitação DNS, esta é encaminhada para o servidor DNS local, que será responsável por dar prosseguimento à solicitação.
#### Exemplo de funcionamento
> Suponha que o hospedeiro cis.poly.edu queira o endereço IP do hospedeiro gaia.cs.umass.edu. Suponha também o servidor DNS local para o primeiro hospedeiro seja dns.poly.edu, enquanto que o servidor autoritativo do segundo hospedeiro seja dns.cs.umass.edu

O funcionamento das chamadas DNS se darão da seguinte forma:
1. Hospedeiro envia solicitação de mapeamento para servidor DNS local
2. Servidor DNS local encaminha solicitação para servidor DNS raiz
3. Servidor DNS raiz retorna lista de servidores TLD responsáveis pelo domínio edu
4. Servidor DNS local envia requisição para um servidor DNS TLD
5. Servidor DNS TLD retorna o endereço IP do servidor DNS autoritativo do hospedeiro buscado
6. Servidor DNS local envia requisição para o servidor DNS autoritativo
7. Servidor DNS autoritativo retorna endereço IP do hospedeiro buscado
8. Servidor DNS local retorna IP do hospedeiro buscado para o hospedeiro solicitante
![[Pasted image 20251012015452.png|Ilustração das etapas de funcionamento]]
#### Tipos de requisição
- Requisições recursivas
	- Requisitante delega a responsabilidade de encontrar um dado mapeamento para a entidade requisitada
- Requisições iterativas
	- Entidade requisitada retorna resposta à solicitação ou identificador de outra entidade a ser contatada

![[Pasted image 20251012015619.png|Comparação de requisição recursiva X iterativa]]
### Caching no DNS
Quando um servidor descobre um mapeamento, este é armazenado no servidor, dessa forma, novas requisições acerca deste mapeamento são respondidas prontamente, com essas entradas armazenadas sendo descartadas após certo tempo.
## Registros no DNS
Servidores DNS armazenam os chamados registros de recursos (RR), incluindo os registros que proveem o mapeamento para endereços IP. Cada mensagem de resposta contém pelo menos um RR.

Um RR é uma quádrupla contendo os seguintes campos:
- Nome
- Valor
- Tipo
- TTL (Time To Live)
	- Define o tempo de validade da informação. Após este tempo, o registro deve ser removido de um cache

Os significados de nome e valor dependem do tipo do registro:
- Se Tipo = A, então Nome representa o nome de uma máquina e Valor representa o endereço IPV4
- Se Tipo = AAAA, então Nome representa o nome de uma máquina e Valor representa o endereço IPV6
- Se Tipo = NS, então Nome é um domínio (e.g., usp.br) e Valor é o nome de um servidor autorizado que sabe como obter os endereços das máquinas neste domínio
- Se Tipo = CNAME, então Valor é o nome canônico de um hospedeiro que tem apelido Nome
- Se Tipo = MX, então Valor é o nome canônico de um servidor de mensagens que tem apelido Nome
## Mensagens DNS
DNS possui dois tipos de mensagens, ambas com o mesmo formato: solicitação e resposta

![[Pasted image 20251012022739.png|Diagrama estrutura de mensagens DNS]]
- Primeiros 12 bytes referem-se ao cabeçalho
	- Identificação da mensagem (16 bits)
	- Flags variados (16 bits)
		- Flag de identificação de uma solicitação ou resposta (1 bit)
		- Flag de autoridade indicando se um servidor DNS é um servidor autorizado (1 bit)
		- ...
	- Valores dos outros campos indicam a quantidade de perguntas, respostas (RRs), RRs de outros servidores autorizados, e possíveis informações adicionais (RRs)