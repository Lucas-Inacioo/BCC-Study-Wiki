## Comunicação entre processos
### Processo
> Programa em execução em uma máquina

* Dentro de uma mesma máquina, dois processos podem se comunicar por meio de memória compartilhada
* Processos em execução em diferentes máquinas comunicam-se necessariamente por meio da troca de mensagens
	* Protocolo da camada de aplicação
### Aplicação de rede
> Processos distribuídos que se comunicam

* São executados nas máquinas hospedeiras
* Trocam mensagens para implementar a funcionalidade da aplicação
* Exemplo: e-mail, Web, compartilhamento de arquivos, mensagens instantâneas
## Protocolo da camada de aplicação
* Utilizam os serviços providos pelos protocolos da camada de transporte (TCP, UDP)
* Define:
* Tipo de mensagens trocadas entre as entidades funcionais que formam o sistema
	* Mensagens de requisição e resposta
* Sintaxe dos vários tipos de mensagens
	* Campos nas mensagens e como estes campos estão delimitados
	* Semântica dos campos, isto é, o significado das informações nos campos
	* Regras para determinar quando e como uma entidade envia mensagens e responde às mesmas
## Sockets
> Interface entre a camada de aplicação e a camada de transporte (API)

* Processos enviam e recebem mensagens por meio de sockets
* Analogia com uma “porta”
	* Processo envia mensagem pela porta
	* Processo assume a existência de uma infraestrutura de transporte do outro lado da porta que se encarregará de levar a mensagem para um outro processo
![[Pasted image 20251004030701.png|Demonstração sockets]]
## Endereçamento de processos
> Para que um processo seja capaz de receber mensagens, este deve possuir um identificador

* O identificador de processo (PId) gerado pelo sistema operacional para gerenciar a execução de um programa é suficiente para identificar um processo em rede?
	* Não
	* O identificador de um processo não é padronizado
	* Vários processos em máquinas distintas podem possuir o mesmo identificador
* Toda máquina possui um endereço único de 32/128-bits (IP)
* O endereço IP de uma máquina na qual um processo está em execução é suficiente para identificar o processo?
	* Não
	* Vários processos podem estar em execução na mesma máquina
* Identificador deve incluir tanto o endereço IP quanto o número da porta associada ao processo na máquina hospedeira
* Exemplos:
	* Servidor HTTP (porta 80)
	* Servidor de e-mail (porta 25)
## Serviços de suporte
### Transferência (confiável) de dados
* Se um protocolo fornece um serviço de recebimento de dados garantido, ele fornecerá uma transferência confiável de dados
	* Algumas aplicações toleram alguma perda de dados, as chamadas aplicações tolerantes a perda
		* Áudio, vídeo
	* Outras aplicações não toleram nenhuma perda de dados (100% de confiabilidade)
		* Transferência de arquivos, telnet, e-mail, web
### Vazão
* Um dado protocolo da camada de transporte pode em princípio oferecer uma vazão disponível garantida a uma taxa específica
* A partir deste tipo de serviço, uma aplicação pode solicitar uma vazão garantida de r bits/s
	* Exemplo: aplicação de telefonia pela Internet com codificação de voz a 32 Kbits/s e este protocolo garantiria que esta vazão mínima esteja sempre disponível
* Algumas aplicações necessitam de vazão definida para funcionar
	* Aplicações sensíveis à largura de banda
* Outras utilizam qualquer capacidade disponível
	* Aplicações elásticas
### Temporização
* Algumas aplicações exigem um baixo atraso na entrega dos dados
	* Jogos online
### Segurança
* Um dado protocolo pode oferecer um ou mais serviços de segurança a uma dada aplicação de modo a garantir a confidencialidade e a integridade dos dados transmitidos
![[Pasted image 20251004035305.png|Exemplo de aplicações e requisitos de suporte]]
![[Pasted image 20251004035656.png|Aplicações e seus protocolos de aplicação/transporte]]