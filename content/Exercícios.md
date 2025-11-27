Considere uma rede de datagramas que utiliza endereços de 8 bits. Suponha que um roteador utilize compatibilização com o prefixo mais longo e tenha a tabela de repasse abaixo. Para cada interface, forneça a faixa associada de endereços destino e o nro de endereços em cada faixa.

![[Pasted image 20251125215630.png|Tabela de prefixos]]
- 8 Bits - 2 prefixo = 6 bits de endereço
- $2^{6}= 64$ endereços em cada faixa
- Faixas:
	- 0: 00000000 - 00111111
	- 1: 01000000 - 01111111
	- 2: 10000000 - 10111111
	- 3: 11000000 - 11111111
------------
Considere a rede abaixo e assuma que cada nó saiba inicialmente os custos para cada um de seus vizinhos
![[Pasted image 20251126101049.png|Rede]]
**A**) Calcule o caminho de menor custo de Y para todos os nós da rede:
**B**) Considere agora o algoritmo de vetor de distância e mostre as entradas da tabela distância para o nó Z

Usando dijkstra:
	Passo 0 (Y):
		Y = 0
		X = 1
		Z = 10
		V = 15
		U = $\infty$
	Passo 1 (YX):
		Y = 0
		X = 1
		Z = 3
		V = 15
		U = 3
	Passo 2 (YXZ):
		Y = 0
		X = 1
		Z = 3
		V = 8
		U = 3
	Passo 3 (YXZU):
		Y = 0
		X = 1
		Z = 3
		V = 4
		U = 3

Usando algoritmo de vetor de distância:

<div>
<table class="tg">
  <thead>
    <tr>
      <th>Dz()</th>
      <th>V</th>
      <th>X</th>
      <th>Y</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>U</td><td>6</td><td>4</td><td>13</td>
    </tr>
    <tr>
      <td>V</td><td>5</td><td>5</td><td>14</td>
    </tr>
    <tr>
      <td>X</td><td>8</td><td>2</td><td>11</td>
    </tr>
    <tr>
      <td>Y</td><td>9</td><td>3</td><td>10</td>
    </tr>
  </tbody>
</table>
</div>
----------------
![[Pasted image 20251126162745.png|Exemplo de entrada]]
- Divisão XOR
	- Fazer XOR a cada etapa do gerador com os dados + R (G.len - 1) zeros
	- Se a palavra que está sendo dividida começa com 0, XOR com palavra de zeros em vez do gerador
	- Resto vai ser adicionado na palavra

Considere o exemplo apresentado no slide anterior (G = 1001 e palavra codificada C = 101110011). Considere que o receptor receba a seguinte palavra C’ = 111110011. Demonstre que o receptor será efetivamente capaz de identificar o erro de transmissão.

111110011 deve ser múltiplo (XOR) de G para não haver erros

```text
1111 10011
1001
--------- XOR
0110 10011      (1111 ⊕ 1001 = 0110; desce o próximo bit → 01101)

01101 0011
01001
--------- XOR
00100 0011      (1101 ⊕ 1001 = 0100; desce o próximo bit → 001000)

001000 011
001001
--------- XOR
000001 011      (1000 ⊕ 1001 = 0001; desce o próximo bit → 0000010)

0000010 11
0000000        (não dá pra continuar, então uso 0000)
--------- XOR
0000010 11      (fica igual; desce o último bit → 00000101)

00000101 1
00000000
--------- XOR
000001011       (mesma coisa, agora XOR com 1001)

000001011
000001001
--------- XOR
000000010  ← resto (≠ 000, logo não é múltiplo de G)
```

-----------------
No protocolo CSMA/CD das redes Ethernet, o adaptador espera K\*512 o tempo de transmissão de um bit depois de uma colisão, onde K é escolhido de forma aleatória. Para K = 100, quanto tempo o adaptador espera até que ele tente retransmitir em uma rede Ethernet de 10 Mbps? E em uma rede Ethernet de 100 Mbps?

10Mbps = 10^6 bits por segundo

K = 100; 100Mbps
T = 512 \* 100 / (100 \* 10^6) = 0.000512 segundos = 0.512 ms

K = 100; 10Mbps
T = 512 \* 100 / (10 \* 10^6) = 0.00512 segundos = 5.12 ms