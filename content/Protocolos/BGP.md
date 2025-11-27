> Border Gateway Protocol

- Protocolo de roteamento inter-AS
- Provê a cada AS, meios para
	- Obter de ASs vizinhos informações de alcance de sub-redes
	- Propagar as informações de alcance a todos os roteadores internos do AS
	- Determinar rotas adequadas para sub-redes
- Pares de roteadores trocam informações de roteamento através de conexões TCP semipermanentes
	- Há uma conexão para cada enlace que conecta dois roteadores que estão em dois ASs diferentes (eBGP)
	- Também há conexões BGP entre roteadores dentro de um mesmo AS (iBGP)
- Conexão TCP, juntamente com mensagens enviadas, é denominada sessão BGP
	- Sessão BGP nem sempre corresponde a um enlace físico entre roteadores pares BGP
![[Pasted image 20251126142608.png|Conexões BGP]]

- BGP usa prefixos ciderizados para informar quais destinos podem ser alcançados via seus ASs vizinhos
- No BGP, cada AS é identificado por um número de sistema autônomo (ASN) globalmente exclusivo
	- ASNs são atribuídos pela ICANN
- Quando um roteador anuncia um prefixo para uma sessão BGP, este inclui vários atributos
	- Atributo AS-PATH
		- Contém os ASs pelos quais passou o anúncio com o prefixo
	- Atributo NEXT-HOP
		- Um par de ASs pode ter vários enlaces físicos conectados diretamente a eles
		- Utilizado em um anúncio para informar o endereço IP do roteador que faz o anúncio
### Seleção de rotas
Um roteador pode conhecer mais de uma rota para um determinado prefixo e o roteador deve selecionar uma dentre as rotas possíveis

Regras de eliminação de rotas:
- Rotas recebem como um de seus atributos um valor de preferência local
	- Valor obtido automaticamente ou definido pelo administrador
	- São selecionadas rotas com valor de preferência mais altos
- Para rotas com um mesmo valor de preferência, são selecionadas rotas com o ASPATH mais curto
- Para rotas com o mesmo tamanho do ASPATH, são selecionadas as rotas que tenha o roteador NEXT-HOP mais próximo
### Política de roteamento
![[Pasted image 20251126150219.png|Esquema de rede]]
- Todo tráfego que entra em uma rede stub deve ser destinada a esta rede, enquanto que todo tráfego que sai deve ter tido origem nesta rede
- Como impedir que tráfego entre B e C seja repassado através de X?
	- X anuncia (para B e C) que não há quaisquer outros destinos a não ser ele mesmo
- B fica sabendo da existência de uma rota para W através de A. B anuncia a rota BAW para X
	- B deveria anunciar a rota BAW para C? Como B pode evitar que C repasse pacotes destinados a W?
	- B não anuncia a rota para C, a menos que B e C tenha algum acordo individual de parceria para o roteamento mútuo de tráfego entre eles