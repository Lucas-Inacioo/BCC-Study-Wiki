Um dos primeiros protocolos de roteamento intra-AS da Internet:
- Protocolo de vetor de distâncias
- Usa contagem de saltos (hop count) como métrica de custo
	- Assim, cada enlace tem custo 1
- Os custos são definidos desde um roteador de origem até uma sub-rede de destino
	- Salto indica o número de sub-redes percorridas ao longo do caminho mais curto entre o roteador de origem e uma sub-rede destino, incluindo a sub-rede destino
	- Custo máximo de um caminho é limitado a 15
	- Tabelas de roteamento são trocadas entre vizinhos a cada 30 segundos usando uma mensagem resposta RIP (anúncio)
	- ![[Pasted image 20251126104947.png|Exemplo número de saltos]]

## Tabela de roteamento
Cada roteador mantém uma tabela RIP denominada tabela de roteamento. A Tabela de roteamento inclui o vetor de distâncias e a tabela de repasse desse roteador

![[Pasted image 20251126105239.png|Rede hipotética]]
![[Pasted image 20251126105251.png|Tabela de roteamento do roteador D]]
Ao receber um anúncio (informações da tabela de roteamento de outro roteador), altera sua própria tabela se houver mudança no caminho melhor

![[Pasted image 20251126105434.png|Anúncio do roteador A]]
![[Pasted image 20251126105450.png|Nova tabela do roteador D, com caminho melhor para Z]]Se um roteador não receber nenhuma mensagem de anúncio de seu vizinho pelo menos uma vez a cada 180 segundos, esse vizinho será considerado inoperante, modificando sua tabela local e propagando para vizinhos.

Roteadores trocam mensagens de requisição e resposta via UDP, podendo requisitar informações sobre o custo de seu vizinho até algum destino a qualquer momento usando uma mensagem de requisição RIP.