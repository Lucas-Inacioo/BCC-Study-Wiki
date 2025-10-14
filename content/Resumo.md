## Redes de computadores
> Conjunto de <span style="color:#00b0f0">dispositivos computacionais autônomos interconectados por meio de uma dada tecnologia de telecomunicação</span>.

Busca permitir o <span style="color:#00b0f0">compartilhamento de recursos, meio eficiente de comunicação, suporte às necessidades de uma organização e entretenimento</span>.

Redes possuem duas estruturas de aplicação distribuída possíveis, o [[Modelo Cliente-Servidor]], em que os <span style="color:#00b0f0">papéis são fixos</span>, no qual a <span style="color:#00b0f0">entidade cliente solicita a execução de um dado serviço à entidade servidor, que provê este serviço</span>.

A outra estrutura possível é o [[Modelo Não-Hierárquico]], no qual as <span style="color:#00b0f0">entidades interagem de maneira simétrica, agindo como cliente e servidor em um mesmo contexto</span>. Esta estrutura também é conhecida como <span style="color:#00b0f0">peer-to-peer</span>.

Existem também duas formas de classificar redes, sendo elas [[Classificação Quanto À Escala|quanto à escala]] e [[Classificação Quanto À Tecnologia De Transmissão|quanto à tecnologia de transmissão]]. Na classificação quanto à escala temos uma classificação que leva em conta o <span style="color:#00b0f0">tamanho físico da rede</span>, já a tecnologia de transmissão se subdivide em dois subtipos, as <span style="color:#00b0f0">redes de difusão</span> e as <span style="color:#00b0f0">redes ponto-a-ponto</span>.

Nas redes de difusão temos <span style="color:#00b0f0">apenas um canal de comunicação</span>, compartilhado por todas as máquinas da rede. Logo, mensagens enviadas à rede são <span style="color:#00b0f0">recebidas por todas as outras</span>, necessitando informar seu destinatário, ou campos especiais quando deseja ser transmitida para múltiplas máquinas.

Por outro lado, as redes ponto-a-ponto possuem <span style="color:#00b0f0">múltiplas conexões entre pares </span>individuais de máquinas, fazendo com que, pacotes possam precisar <span style="color:#00b0f0">passar por múltiplas máquinas</span> até seu destino.

## Internet
>  Rede mundial de computadores.

A internet possui uma divisão quanto à sua estrutura, primeiramente, vamos tratar da <span style="color:#00b0f0">periferia da rede</span>, composta por <span style="color:#00b0f0">sistemas finais</span>, os dispositivos computacionais conectados à rede, ou chamados de <span style="color:#00b0f0">hospedeiros</span>. Esses hospedeiros são divididos em <span style="color:#00b0f0">clientes</span> e <span style="color:#00b0f0">servidores</span>, executando <span style="color:#00b0f0">aplicações</span> e utilizando [[Protocolos de Comunicação]], principalmente o [[TCP IP#TCP|TCP]] e o [[UDP]].

Agora, tratando sobre o <span style="color:#00b0f0">núcleo da rede</span>, temos um <span style="color:#00b0f0">emaranhado de roteadores interconectados</span> e surge a discussão sobre <span style="color:#00b0f0">como transferir dados pela rede</span>. Para isso, duas abordagens aparecem, a [[Comutação de pacotes]] e a [[Comutação de circuitos]].

Na <span style="color:#00b0f0">comutação de circuitos</span>, temos um circuito <span style="color:#00b0f0">dedicado por chamada</span>, tal qual na rede telefônica. Para isso, é se utilizado uma <span style="color:#00b0f0">conexão fim a fim</span> entre hosts, com <span style="color:#00b0f0">recursos dedicados</span>, <span style="color:#00b0f0">sem compartilhamento</span> e a <span style="color:#00b0f0">necessidade de estabelecimento do circuito</span>. Redes de comutação de circuitos podem ser multiplexadas, dividindo os recursos em pedaços, e alocando-os aos circuitos.

Nessa <span style="color:#00b0f0">multiplexação</span> temos duas divisões, a <span style="color:#00b0f0">divisão por frequência</span> e a <span style="color:#00b0f0">divisão por tempo</span>. Na divisão por frequência, o <span style="color:#00b0f0">espectro de frequência é dividido</span> entre as conexões da rede, com a linha telefônica, por exemplo, utilizando uma frequência de 4 KHz.

Já na <span style="color:#00b0f0">divisão por tempo</span> o enlace é dividido em <span style="color:#00b0f0">quadros</span> de duração fixa, cada quadro é dividido em um número fixo de <span style="color:#00b0f0">slots</span> e cada <span style="color:#00b0f0">conexão</span> recebe um slot em cada quadro.

![[Pasted image 20250926225145.png|Comparação entre FDM e TDM| FDM x TDM]]

Por fim, temos as <span style="color:#00b0f0">redes de acesso</span>, o <span style="color:#00b0f0">enlace físico que conecta um sistema final a um roteador de borda</span>, possuindo diferentes classificações e tecnologias para tal. Isso resulta em diferentes formas de transporte de dados no <span style="color:#00b0f0">meio físico</span>, ocorrendo por <span style="color:#00b0f0">meios guiados</span> (sólidos) e <span style="color:#00b0f0">meios não guiados</span> (propagação livre).

A internet é uma <span style="color:#00b0f0">rede de redes</span> com hierarquia de provedores, e no centro desta hierarquia estão os provedores globais, chamados de <span style="color:#00b0f0">backbones</span> ou ISPs Tier-1, seguidos dos ISPs Tier-2 e Tier-3.

Os<span style="color:#00b0f0"> ISPs Tier-1</span> possuem abrangência internacional/intercontinental e conectam-se diretamente uns com os outros ou podem estar associados a pontos de troca da Internet. Os <span style="color:#00b0f0">ISPs Tier-2</span> são provedores intermediários, conectados a pelo menos um provedor global e podem conectar-se a outros provedores por meio de pontos de troca da Internet. por fim, os <span style="color:#00b0f0">provedores de nível 3</span> e os <span style="color:#00b0f0">provedores ISP de acesso</span> estão no fim da hierarquia, sendo os pontos mais próximos dos sistemas finais.

Redes são sistemas complexos, com isso, surgem <span style="color:#00b0f0">camadas hierárquicas</span> para dividir e tratar a complexidade. Logo, uma camada faz uso dos serviços <span style="color:#00b0f0">providos pela camada inferior</span> para <span style="color:#00b0f0">prover um ou mais serviços para a camada superior</span>.

Com a finalidade de padronizar a estrutura de comunicação nessas redes, surgem modelo para a interconexão, dois principais são o [[OSI]] e o [[TCP IP]].
### OSI
O modelo OSI segue alguns princípios, criando uma camada quando houver necessidade de outro grau de abstração, com cada camada executando uma função bem definida e minimizando o fluxo de informações pelas interfaces.

Com isso, são definidas <span style="color:#00b0f0">7 camadas</span>:

Camada <span style="color:#00b0f0">física</span>
- Transmissão de bits normais por um canal de transmissão
Camada de <span style="color:#00b0f0">enlace de dados</span>
- Transformar um canal de comunicação em uma linha que pareça livre de erros de transmissão
Camada de <span style="color:#00b0f0">rede</span>
- Controla a operação da sub-rede
Camada de <span style="color:#00b0f0">transporte</span>
- Permite a conexão ponta a ponta de um programa em uma máquina origem com um programa semelhante em uma máquina destino
Camada de <span style="color:#00b0f0">sessão</span>
- Permite o estabelecimento de sessões de comunicação entre usuários em máquinas diferentes
Camada de <span style="color:#00b0f0">apresentação</span>
- Relacionada com o significado (sintaxe e semântica) das informações transmitidas
Camada de <span style="color:#00b0f0">aplicação</span>
- Provê um conjunto de protocolos (aplicações) frequentemente utilizados

O modelo OSI tinha alguns problemas, levando à utilização na internet, principalmente, do modelo [[TCP IP]]. Esses problemas decorrem do modelo TCP/IP já estar sendo utilizado quando da concepção do modelo OSI, camadas desnecessárias, implementações lentas e pesadas e motivos políticos.
### TCP/IP
> Modelo de referência adotado na Internet

Diferentemente do modelo OSI, o TCP/IP é estruturado em <span style="color:#00b0f0">cinco camadas</span> de protocolos:

Camada <span style="color:#00b0f0">física</span>
* Transmissão de bits em um canal de comunicação 
Camada de <span style="color:#00b0f0">enlace</span>
* Transporte de dados entre elementos de rede vizinhos
Camada de <span style="color:#00b0f0">rede</span>
* Roteamento de datagramas da origem para o destino
Camada de <span style="color:#00b0f0">transporte</span>
* Transferência de dados entre processos em execução em máquinas distintas
Camada de <span style="color:#00b0f0">aplicação</span>
* Contém um conjunto de protocolos de suporte a aplicações de rede

![[Pasted image 20251004004049.png|Comparação modelos OSI e TCP/IP]]
## Modelos arquitetônicos
Aplicações possuem uma <span style="color:#00b0f0">arquitetura</span>, definida por seu projetista. Essa arquitetura define a disposição da aplicação entre as diferentes máquinas hospedeiras, com algumas em destaque.

A primeira a ser comentada é a arquitetura <span style="color:#00b0f0">cliente-servidor</span>. Nesta arquitetura, o servidor possui um <span style="color:#00b0f0">endereço fixo</span> conhecido dos clientes, com o cliente sempre iniciando a comunicação com o servidor e não se comunicando uns com os outros.

Outra arquitetura de destaque é o <span style="color:#00b0f0">P2P</span>, no qual máquinas hospedeiras são chamadas de <span style="color:#00b0f0">peers</span>, se <span style="color:#00b0f0">comunicando diretamente uns com os outros</span> e <span style="color:#00b0f0">sem um elemento central</span> de comunicação.

Por fim, temos uma <span style="color:#00b0f0">arquitetura híbrida</span>, no qual temos um <span style="color:#00b0f0">elemento central</span> (servidor) combinado com <span style="color:#00b0f0">comunicação direta entre máquinas</span> hospedeiras.
## Sockets
Sockets são a forma como processos enviam e recebem mensagens, isto é, uma <span style="color:#00b0f0">interface</span> entre a <span style="color:#00b0f0">camada de aplicação</span> e a <span style="color:#00b0f0">camada de transporte</span>. O processo assume a existência de uma infraestrutura de transporte que se encarregará de levar a mensagem para um outro processo
### Endereçamento de processos
Para que um processo seja capaz de receber mensagens, este deve possuir um identificador único. Toda máquina possui um endereço único de 32/128-bits, chamado <span style="color:#00b0f0">IP</span>, que somado ao número da porta associada ao processo na máquina hospedeira permitem a identificação do processo.
### Serviços de suporte
Protocolo pode fornecer alguns serviços:
<span style="color:#00b0f0">Transferência confiável de dados</span>
- Recebimento de dados garantido
<span style="color:#00b0f0">Vazão</span>
- Vazão disponível garantida a uma taxa específica
- Aplicações sensíveis à largura de banda x aplicações elásticas
<span style="color:#00b0f0">Temporização</span>
- Baixo atraso na entrega dos dados
<span style="color:#00b0f0">Segurança</span>
- Confidencialidade e a integridade dos dados transmitidos
## HTTP
HTTP é um protocolo de aplicação da Web baseado na [[Modelo Cliente-Servidor|arquitetura cliente/servidor]], sendo, portanto, um protocolo que funciona à partir de requisição e resposta. O protocolo HTTP faz uso do [[TCP IP#TCP|TCP]].

O servidor HTTP é um servidor <span style="color:#00b0f0">stateless</span>, isto é, informações de requisições passadas não são armazenadas.
### RTT
Consiste no tempo que leva para um pacote ir do cliente para o servidor e então de volta ao cliente. Em geral, o <span style="color:#00b0f0">tempo de transmissão</span> de uma requisição usando conexões não persistentes é calculado como 2 RTT adicionado ao tempo de transmissão do objeto.
### HTTP/1.0
Utiliza conexões <span style="color:#00b0f0">não persistentes</span>, transferindo, no máximo, um único objeto por conexão TCP.
### HTTP/1.1
No HTTP 1.1, após o estabelecimento de uma conexão TCP entre um cliente e um servidor, esta conexão é mantida até a ocorrência de um <span style="color:#00b0f0">timeout</span> ou um erro. Além disso, cliente ou servidor podem encerrar a conexão.

Conexões persistentes permitem uma maior economia de tempo e memória da CPU, uma vez que menos conexões TCP precisam ser abertas e fechadas, também possibilitam enviar múltiplas requisições sem esperar cada resposta e reduzir o tráfego na rede ao trocar menos pacotes para iniciar e encerrar conexões.

Podemos dividir as conexões persistentes em <span style="color:#00b0f0">com</span> ou <span style="color:#00b0f0">sem pipelining</span>. Na com pipelining, faz-se necessário <span style="color:#00b0f0">esperar requisição anterior</span> ter sido toda recebida para realizar uma nova, enquanto na conexão sem pipelining, um único RTT pode ser utilizado para fazer <span style="color:#00b0f0">diversas requisições</span>.

#### Métodos de requisição
<span style="color:#00b0f0">GET</span>
- Solicita o retorno de dados
<span style="color:#00b0f0">POST</span>
- Solicita adição de dados
<span style="color:#00b0f0">HEAD</span>
- Obter metadados de um recurso
<span style="color:#00b0f0">PUT</span>
- Solicita substituição de dados
<span style="color:#00b0f0">DELETE</span>
- Solicita deleção de dados
<span style="color:#00b0f0">CONNECT</span>
- Cria um túnel para um dado servidor origem destino
<span style="color:#00b0f0">OPTIONS</span>
- Determine as funcionalidades de um servidor
<span style="color:#00b0f0">TRACE</span>
- Testes
<span style="color:#00b0f0">PATCH</span>
- Solicita edição de dados
### Cache HTTP
Cache HTTP pode ser implementado de duas formas, no <span style="color:#00b0f0">navegador</span> ou por meio de um <span style="color:#00b0f0">servidor proxy</span>. No caso do navegador, cada usuário mantém <span style="color:#00b0f0">seu próprio cache</span>, já com utilização do proxy, vários usuários <span style="color:#00b0f0">compartilham um mesmo cache</span>, permitindo melhor utilização de recursos.

Para evitar que o cache se desatualize com o tempo, surge a utilização do 'get condicional' (linha de cabeçalho <span style="color:#00b0f0">IfModified-Since</span>). Com isso, o servidor de cache envia mensagem de get condicional para o servidor destino e este último somente retorna objeto se tiver sido modificado após a data especificada na requisição.
### Cookies
## HTTP/2
O HTTP/2 utiliza <span style="color:#00b0f0">compressão</span> dos campos de <span style="color:#00b0f0">cabeçalho</span>, com <span style="color:#00b0f0">enquadramento binário</span>, e permite diversas trocas simultâneas na mesma conexão, intercalação de mensagens de solicitação e resposta na mesma conexão.

O HTTP/1 sofre com o efeito <span style="color:#00b0f0">head-of-line</span>, isso se dá pela utilização de 100% das conexões TCP paralelas permitidas, fazendo com que demais requisições necessitem aguardar a finalização de conexões existentes para poderem iniciar.

No HTTP/2 isso se resolve pela <span style="color:#00b0f0">multiplexação</span> requisição/resposta, permitindo a quebra de uma mensagem HTTP em quadros independentes e capazes de serem intercalados e reordenados ao final.

A multiplexação permite uma melhor utilização da conexão TCP, que visa a transferência de grandes quantidades de dados ao longo do tempo, o que não ocorre usualmente nas transferências HTTP, que são curtas e rápidas. Por isso, a reutilização de uma mesma conexão TCP faz um uso mais eficiente da mesma, além de reduzir a sobrecarga associada a múltiplas conexões.

Uma aplicação típica da web consiste de dezenas de recursos, os quais são descobertos pelo cliente por meio do processamento de um documento (HTML) base enviado pelo servidor. Quando em um cliente HTTP/1.1, faz-se necessário a requisição explicita de cada um dos recursos pelo cliente ou a concatenação de recursos em um único arquivo que será quebrado pelo cliente posteriormente, esta segunda prática é chamada <span style="color:#00b0f0">resource inlining</span>.

No HTTP/2, para evitar essa necessidade, há a introdução do <span style="color:#00b0f0">server push</span>, permitindo que o servidor se antecipe e envie um conjunto de recursos associados sem que o cliente tenha que solicitá-los, dessa forma, reduzindo a latência adicional dessas chamadas.

Todos os fluxos de push são iniciados pelo envio pelo servidor de quadros do tipo <span style="color:#00b0f0">PUSH_PROMISE</span>, que são enviados antes da resposta, isto é, quadros do tipo <span style="color:#00b0f0">DATA</span>, sinalizam que o servidor tem a intenção de enviar determinados recursos, dessa forma evitando que o cliente crie e envie novas requisições para recuperar tais dados associados.
## FTP
O FTP é um protocolo para transferência de arquivos de e para um hospedeiro remoto, com [[Modelo Cliente-Servidor|arquitetura cliente/servidor]].

O protocolo FTP prevê a <span style="color:#00b0f0">separação</span> das conexões de controle e dados, essa separação das informações de controle e dados em conexões distintas é chamada "<span style="color:#00b0f0">out-of-band</span>", diferente da conexão "in-band", utilizada por protocolos como o [[SMTP]] ou [[HTTP]].
## Correio eletrônico
Um correio eletrônico é composto por <span style="color:#00b0f0">clientes</span> de e-mail, usados na composição, edição e leitura de mensagens, um <span style="color:#00b0f0">servidor</span>, servindo de caixa postal contendo mensagens recebidas e o <span style="color:#00b0f0">protocolo</span> [[SMTP]].
### SMTP
O protocolo SMTP se baseia na <span style="color:#00b0f0">transferência direta</span> entre servidores de mensagens, <span style="color:#00b0f0">sem a utilização de intermediários</span> e, quando o servidor receptor não está disponível, o servidor de origem tenta transmitir a mensagem periodicamente.

Tanto o [[HTTP]] quanto o SMTP utilizam o [[TCP IP|TCP]] para a transferências das mensagens, utilizando-se de conexões persistentes. Porém, no [[HTTP]], de maneira geral, a <span style="color:#00b0f0">direcionalidade</span> das mensagens parte do servidor para o cliente, enquanto no SMTP, há uma unilateralidade, com as mensagens sempre partindo do cliente para o servidor. Essas direções recebem o nome de "pull", no [[HTTP]], E "push" no SMTP.

Transferência de mensagens do cliente de email para o servidor origem e do servidor origem para o servidor destino utilizam o SMTP. Por outro lado, protocolos de<span style="color:#00b0f0"> acesso a mensagens</span> são utilizados para buscar a mensagem no servidor, estes protocolos são o [[POP]], [[IMAP]] e [[HTTP#HTTP e correio eletrônico|HTTP]].

O protocolo <span style="color:#00b0f0">POP</span> não possui informações de estado entre sessões e não permite criação e gerência de pastas. Já o protocolo <span style="color:#00b0f0">IMAP</span> mantém todas as mensagens no servidor de email, também permitindo criar e organizar mensagens em pastas.

Por fim, o <span style="color:#00b0f0">HTTP</span> é utilizado na implementação de um <span style="color:#00b0f0">webmail</span>, que tipicamente combina a aplicação de webmail em execução em um servidor de aplicação a servidores SMTP e IMAP, que possibilitam o envio e receptação de mensagem de e-mail e o gerenciamento das mensagens.
## DNS
O DNS consiste em uma base de dados <span style="color:#00b0f0">distribuída</span> e <span style="color:#00b0f0">hierárquica</span> implementada por meio de vários <span style="color:#00b0f0">servidores</span>, isto é, nenhum servidor possui todas as informações. Além disso, o DNS é um <span style="color:#00b0f0">protocolo</span> de aplicação em que hospedeiros, roteadores e servidores de nome utilizam para fazer solicitações à base de dados distribuída.

Três são os serviços providos pelo DNS, <span style="color:#00b0f0">mapeamento de nomes para endereços IP</span>, <span style="color:#00b0f0">apelidos para máquinas e servidores de e-mail</span> e <span style="color:#00b0f0">distribuição de carga</span>.

O DNS ser um sistema distribuído é um ponto crucial no seu funcionamento pois, dessa forma, <span style="color:#00b0f0">não se tem um único ponto de falhas</span>, <span style="color:#00b0f0">evita-se um grande volume de tráfego para um único ponto</span> e uma <span style="color:#00b0f0">base de dados distante da maior parte dos sistemas</span>, além de <span style="color:#00b0f0">facilitar a manutenção</span>.

Os servidores DNS são estruturados em quatro níveis, raiz, domínio, autorizado e local. O funcionamento das chamadas DNS se darão de forma iterativa ou recursiva.

![[Pasted image 20251012015619.png|Comparação de requisição recursiva X iterativa]]

Quando um servidor descobre um mapeamento, este é armazenado no servidor, dessa forma, novas requisições acerca deste mapeamento são respondidas prontamente, com essas entradas armazenadas sendo descartadas após certo tempo, dessa forma permitindo o cache.
## Modelo de serviço do melhor esforço
O protocolo de rede (IP) se baseia no modelo do melhor esforço.

Isto é, <span style="color:#00b0f0">não há garantias de sucesso</span>:
- Sem garantias de entrega dos segmentos
- Sem garantias de entrega da ordem dos segmentos
- Sem garantias da integridade dos dados
## Camada de transporte
Causa a percepção de que as máquinas estão <span style="color:#00b0f0">diretamente conectadas</span> e seus serviços e protocolos são executados somente em máquinas finais.

Os serviços providos são a entrega confiável e em ordem de segmentos, controle de congestionamento, controle de fluxo e o estabelecimento de conexão, providos pelo [[TCP IP#TCP|TCP]], além de entrega não confiável e fora da ordem de segmentos, provido pelo [[UDP]].
### UDP
O UDP é um protocolo de transporte simples, baseado no [[Modelo de serviço do melhor esforço]]. Com isso, <span style="color:#00b0f0">segmentos podem ser perdidos e/ou entregues fora de ordem</span>.

Dadas as características do protocolo, qual a necessidade de se ter um protocolo como o UDP para transporte de dados?

- UDP possibilita um <span style="color:#00b0f0">controle</span> mais apurado sobre qual dado é enviado e quando este dado é enviado, permitindo que os dados recebidos sejam imediatamente transmitidos (sem controle de congestionamento).
- UDP <span style="color:#00b0f0">não estabelece conexão</span>, levando à um <span style="color:#00b0f0">menor atraso</span> para a transmissão dos dados, um fator crítico em algumas situações.
- UDP não mantém o estado da conexão, por isso, <span style="color:#00b0f0">recursos não são consumidos para manter informações de estado</span>, fazendo com que o servidor possa potencialmente tratar as requisições de um número maior de clientes.
- UDP possui tamanho de <span style="color:#00b0f0">cabeçalho menor</span>, se comparado ao TCP.
- Funcionalidades de confiabilidade e controle de congestionamento podem ser implementadas pela aplicação.
#### Soma de verificação
Objetiva <span style="color:#00b0f0">detectar erros</span> na transmissão e manipulação dos segmentos, para tal, trata o conteúdo dos segmentos como sequências de inteiros de 16 bits e a soma de verificação é calculada por meio da adição do complemento de 1 à soma do conteúdo do segmento.

A importância da verificação se dá pela <span style="color:#00b0f0">não garantia</span> de que todos os protocolos das camadas inferiores proveem controle de erros, assim como a possibilidade de introdução quando da manipulação do segmento.
##### Edge cases
- No evento de dados não múltiplos de 16, deve-se complementar a palavra do último segmento com zeros à direita
- No caso de um dígito "vai-um" no bit mais à direita, esse deve ser adicionado ao começo (mais a direita) da palavra
### TCP
#### Sequência e reconhecimento
É utilizado um <span style="color:#00b0f0">número de sequência</span> para a identificação sequencial dos dados enviados pelo remetente para o destinatário, que não identifica os pacotes, mas sim a sequência de bytes, demonstrando qual o número do <span style="color:#00b0f0">primeiro byte</span> de dados do segmento.

Além disso, é utilizado um <span style="color:#00b0f0">número de reconhecimento</span>, indicando o número de sequência do próximo byte <span style="color:#00b0f0">esperado</span> do outro lado visando <span style="color:#00b0f0">confirmar o recebimento de dados</span>, por meio de mensagens de reconhecimento <span style="color:#00b0f0">acumulativas</span>.

O TCP <span style="color:#00b0f0">não define a política do receptor </span>quando este recebe segmentos fora da ordem, sendo uma questão de implementação a decisão de <span style="color:#00b0f0">descartar ou manter</span>.
#### Temporização de retransmissão
É necessário notar que o tempo de timeout deve ser <span style="color:#00b0f0">maior que RTT</span>, porém, o RTT é uma medida variável, fazendo com que ao definirmos um tempo de <span style="color:#00b0f0">timeout muito pequeno</span>, causemos <span style="color:#00b0f0">timeouts prematuros</span> e, portanto, retransmissões desnecessárias. Por outro lado, um <span style="color:#00b0f0">timeout muito grande</span> resulta em <span style="color:#00b0f0">reação tardia</span> à perda de segmentos.
### Transporte de dados confiável
O protocolo TCP provê um serviço de <span style="color:#00b0f0">transferência confiável</span> de dados fazendo uso do serviço de transferência de datagramas não confiável provido pelo IP, por meio do uso de <span style="color:#00b0f0">mensagens de reconhecimento acumulativas</span> e do uso de um <span style="color:#00b0f0">único temporizador</span> para a retransmissão das mensagens.

Para ocorrer a retransmissão de uma mensagem, deve ocorrer o <span style="color:#00b0f0">esgotamento de temporização</span> (timeout) ou recebimento de <span style="color:#00b0f0">mensagens de reconhecimento duplicadas</span>.

Usualmente, o tempo de timeout é longo, com grandes atrasos antes da retransmissão de um segmento perdido. No entanto, o TCP detecta a perda de segmentos por meio de mensagens de reconhecimento duplicadas.

Para solucionar isso, o transmissor utiliza-se da <span style="color:#00b0f0">retransmissão rápida</span>, que consiste no reenvio do segmento antes do timeout, quando no recebimento de 3 mensagens de reconhecimento duplicadas.
### Controle de fluxo de dados
Aplicação que está recebendo dados pode processar estes numa <span style="color:#00b0f0">velocidade inferior à velocidade de chegada</span> de novos dados, dessa forma, surge a necessidade do <span style="color:#00b0f0">controle de fluxo de dados</span>, que adequa a taxa de transmissão com a taxa de consumo.

O receptor informa o espaço disponível para o emissor incluindo o valor de <span style="color:#00b0f0">RcvWindow</span> nos segmentos, dessa forma o emissor limita o envio de dados não reconhecidos ao valor de RcvWindow, o que garante que o buffer do receptor não irá encher.