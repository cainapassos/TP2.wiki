## Exercício de aquecimento A [10%]: Variação do tamanho da janela.
***
<p align="justify">
Para a realização do exercício A, foi efetuada a variação da Janela fixa com valores de 10 em 10, com o início da Janela em 10 e seu maior tamanho 100, com uma série de 15 repetições em cada janela fixa. O valor da janela fixa não apresenta um bom resultado, com o tamanho da janela fixa em momentos que ocorrem o congestionamento, o atraso da rede tem seu valor aumentado rapidamente. A Figura 1, ilustra os valores de <i>Throughput</i> e <i>Delay</i>(ms), é possível verificar que, quanto maior o <i>Throughput</i>, maior o <i>Delay</i>. Com os resultados de cada janela foi .          
</p>
<p align="center">
  <img width="600" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioA/outputs/plot1.png">
</p>
<p align="center">
<b>Figura 1 - Throughput x Delay</b>
</p>
<p align="justify">
Com os valores de cada execução, foi possível possível verificar qual a maior potência (power) obtida, a janela com o tamanho 10 obteve maior desempenho sobre as demais atingindo um maior <i>Throughput</i> e um <i>Delay</i> consideravelmente menor. A Figura 2, demonstra a relação entre <i>Power</i> (Delay / Throughput) e o tamanho de cada janela.
</p>
<p align="center">
<img width="600" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioA/outputs/plot2.png">
</p>
<p align="center">
<b>Figura 2 - Potência x Janela</b>
</p>

***
## Exercício de aquecimento B [40%]: Implemente um esquema AIMD Simples.
***
<p align="justify">
O principal objetivo do controle de congestionamento é aumentar/diminuir a taxa de transmissão (tamanho da janela), verificando a largura de banda utilizável, evitando que ocorra alguma perda. A política de aumento aditivo pode, por exemplo, aumentar a janela de congestionamento em um valor fixo a cada RTT. Quando o congestionamento é detectado, o transmissor diminui a taxa de transmissão por um fator multiplicativo, por exemplo, diminuir a janela de congestionamento pela metade após a perda.

AIMD (<b>A</b>dditive <b>I</b>ncrease/<b>Multiplicative</b> <b>D</b>ecrease) requer um sinal binário de congestionamento. Mais frequentemente, a perda de pacotes serve como sinal, a diminuição multiplicativa é acionada quando um tempo limite ou mensagem de confirmação indica que um pacote foi perdido. Sendo assim, o algoritmo padrão do AIMD possui duas etapas conforme descritas abaixo.

1. <i>slow start</i>: Esta etapa é utilizada no começo de uma transmissão, onde o tamanho da janela cresce exponencialmente até atingir um limite <i>ssthresh</i>, após esse período o algoritmo entra em estado de 

2. <i>congestion avoidance</i>: Esta etapa é responsável por fazer com que o tamanho da janela cresça de forma mais lenta;

<p align="center">
  <img width="400" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioB/fcwnd.png">
</p>

</p>




<p align="center">
  <img width="400" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioA/outputs/tabela1.png">
</p>
<p align="center">
<b>Tabela 1 - Valores AIMD Simples com timeout padrão (1000ms)</b>
</p>