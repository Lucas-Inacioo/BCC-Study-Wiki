Criado pois previsões que o espaço de endereçamento de 32 bits do [[IPv4]] estaria completamente alocado em 2008. Isso foi concretizado em 2012, IANA (ICANN) alocou seu último bloco de endereços IPv4 (/8) em fevereiro de 2011 para as Regional Internet Registries (RIRs).

Além disso, buscava:
- Introduzir modificações no formato do cabeçalho para:
	- Aumentar a velocidade de processamento/repasse
	- Facilitar a provisão de QoS
- Introdução de um endereço “anycast"
	- Roteamento do pacote para qualquer elemento dentre um conjunto de hospedeiros
	- "melhor" servidor dentre servidores replicados

Características do datagrama IPv6:
- Cabeçalho de tamanho fixo (40 bytes)
- Uso de cabeçalhos de extensão se necessário
- Espaço de endereçamento de 128 bits
- Fragmentação não é mais permitida em elementos intermediários
	- Permitida somente na origem
- Versão (4 bits)
- Classe de tráfego (8 bits)
	- Substitui o campo Tipo de Serviço (TOS) do IPv4
- Rótulo de fluxo (20 bits)
	- Identifica datagramas que estão no mesmo fluxo
- Comprimento de carga útil (16 bits)
	- Contém apenas o número de bytes da carga sendo transportada
	- Também inclui o tamanho dos cabeçalhos de extensão
- Próximo cabeçalho (8 bits)
	- Identifica o protocolo da camada superior
	- Em vez disso, se houverem cabeçalhos de extensão, identifica a identidade do primeiro cabeçalho de extensão
- Limite de saltos (8 bits)
	- Indica o número máximo de elementos intermediários (hops) até o destino
	- Substitui o TTL
- Endereço de origem (128 bits)
- Endereço de destino (128 bits)

Com relação ao IPv4:
- Soma de verificação
	- Removida para reduzir tempo de processamento nos nós intermediários
- Opções
	- Permitidas apenas fora do cabeçalho
	- Indicadas por meio do campo “Next Header”
- ICMPv6: nova versão do ICMP
	- Tipos de mensagens adicionais
	- "Packet Too Big"
	- Funções para a gerência de multicast
## Cabeçalho de extensão
> Contém informações extras que são normalmente utilizadas pelo destino

- Número fixo de tipos de extensões (6 extensões definidas)
- Possuem em geral tamanho variável q cada cabeçalho aponta para o próximo (se houver)
- Se múltiplos cabeçalhos estiverem presentes, estes deverão aparecer em uma ordem pré-determinada
	- Exceção é o cabeçalho Destination Options, que pode aparecer duas vezes:
		- Próximo ao início do datagrama para opções que devem ser processadas pelos dispositivos intermediários
		- Final dos cabeçalhos de extensões para opções que devem ser processadas apenas pelo destino
	- Cabeçalho de fragmentação
		- Para evitar a fragmentação é feita a descoberta do MTU do caminho pelo uso do MTU mínimo
		- Quando a fragmentação faz-se necessária, processo similar ao IPv4
		- Datagrama dividido em parte não fragmentável e parte fragmentável
		- Parte não fragmentável inclui o cabeçalho principal do datagrama original e cabeçalhos de extensão que devem estar presentes em todos os fragmentos
		- Parte fragmentável inclui o restante dos cabeçalhos de extensão e os dados transportados
		- ![[Pasted image 20251126084417.png|Fragmentação no IPv6]]
## Transição
> Não é possível atualizar todos os roteadores simultaneamente

Uso de duas abordagens:
- Pilha dupla
	- Uso de roteadores capazes de operar tanto com o IPv4 quanto com o IPv6
	- Roteadores fazem a tradução entre os formatos
	- Pode causar perda de informações
- Tunelamento
	- Datagrama IPv6 carregado como carga de um datagrama IPv4 entre roteadores IPv4
