## Arquitetura da aplicação
> Define a disposição da aplicação entre as diferentes máquinas hospedeiras

* Definida pelo projetista da aplicação
* Arquiteturas predominantes:
	* Cliente-servidor
	* Peer-to-peer
	* Híbrida

### Arquitetura cliente-servidor
* Servidor possui um endereço fixo conhecido dos clientes
* Cliente sempre inicia a comunicação com o servidor
	* Servidor responde às solicitações do cliente
	* Clientes não se comunicam uns com os outros
* Exemplo: servidor Web e navegador (cliente)
![[Pasted image 20251004015853.png|Diagrama cliente-servidor]]
### Arquitetura P2P
* Não existe um elemento central de comunicação
* Máquinas hospedeiras são chamadas de peers
* Peers se comunicam diretamente uns com os outros
* Exemplo: Hamachi
![[Pasted image 20251004015921.png|Diagrama P2P]]
### Arquitetura híbrida
* Uso de um elemento central (servidor) combinado com comunicação direta entre máquinas hospedeiras (peers)
