## Exercício de aquecimento A [10%]: Variação do tamanho da janela.
***
<p align="justify">
Para a realização do exercício A, foi efetuada a variação da Janela fixa com valores de 10 em 10, com o início da Janela em 10 e seu maior tamanho 100, com uma série de 15 repetições em cada janela fixa. O valor da janela fixa não apresenta um bom resultado, com o tamanho da janela fixa em momentos que ocorrem o congestionamento, o atraso da rede tem seu valor aumentado rapidamente. A Figura 1, ilustra os valores de <i>Throughput</i> e <i>Delay</i>(ms), é possível verificar que, quanto maior o <i>Throughput</i>, maior o <i>Delay</i>. Com os resultados de cada janela foi .          
</p>
<p align="center">
  <img width="600" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioA/outputs/plot1.png">
</p>
<p align="center">
<b>Figura 1 Throughput x Delay</b>
</p>
<p align="justify">
Com os valores de cada execução, foi possível possível verificar qual a maior potência (power) obtida, a janela com o tamanho 10 obteve maior desempenho sobre as demais atingindo um maior <i>Throughput</i> e um <i>Delay</i> consideravelmente menor. A Figura 2, demonstra a relação entre <i>Power</i> (Delay / Throughput) e o tamanho de cada janela.
</p>
<p align="center">
<img width="600" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioA/outputs/plot2.png">
</p>
<p align="center">
<b>Figura 2 Potência x Janela</b>
</p>

***
## Exercício de aquecimento B [40%]: Implemente um esquema AIMD Simples.
***
<p align="justify">
O principal objetivo do controle de congestionamento é aumentar/diminuir a taxa de transmissão (tamanho da janela), verificando a largura de banda utilizável, evitando que ocorra alguma perda. A política de aumento aditivo pode, por exemplo, aumentar a janela de congestionamento em um valor fixo a cada RTT. Quando o congestionamento é detectado, o transmissor diminui a taxa de transmissão por um fator multiplicativo, por exemplo, diminuir a janela de congestionamento pela metade após a perda. O resultado é um comportamento do dente de serra que representa a sonda de largura de banda.



AIMD (<b>A</b>dditive <b>I</b>ncrease/<b>Multiplicative</b> <b>D</b>ecrease) requer um sinal binário de congestionamento. Mais frequentemente, a perda de pacotes serve como sinal, a diminuição multiplicativa é acionada quando um tempo limite ou mensagem de confirmação indica que um pacote foi perdido. 
</p>

<table style="undefined;table-layout: fixed; width: 404px">
  <tr>
    <th>ALFA</th>
    <th>BETA</th>
    <th width = 113>THROUGHPUT (Mbits/s)</th>
    <th>DELAY (ms)</th>
    <th>POWER</th>
  </tr>
  <tr>
    <td valign=middle align=center>0,25</td>
    <td valign=middle align=center>0,25</td>
    <td valign=middle align=center>4,62</td>
    <td valign=middle align=center>663</td>
    <td valign=middle align=center>6,97</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,25</td>
    <td valign=middle align=center>0,4</td>
    <td valign=middle align=center>4,62</td>
    <td valign=middle align=center>661</td>
    <td valign=middle align=center>6,99</td>
  </tr>
  <tr>
    <th valign=middle align=center>0,25</th>
    <th valign=middle align=center>0,5</th>
    <th valign=middle align=center>4,62</th>
    <th valign=middle align=center>657</th>
    <th valign=middle align=center>7,03</th>
  </tr>
  <tr>
    <td valign=middle align=center>0,25</td>
    <td valign=middle align=center>0,6</td>
    <td valign=middle align=center>4,62</td>
    <td valign=middle align=center>664</td>
    <td valign=middle align=center>6,96</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,25</td>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>4,59</td>
    <td valign=middle align=center>664</td>
    <td valign=middle align=center>6,91</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,5</td>
    <td valign=middle align=center>0,25</td>
    <td valign=middle align=center>4,73</td>
    <td valign=middle align=center>795</td>
    <td valign=middle align=center>5,95</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,5</td>
    <td valign=middle align=center>0,4</td>
    <td valign=middle align=center>4,74</td>
    <td valign=middle align=center>814</td>
    <td valign=middle align=center>5,82</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,5</td>
    <td valign=middle align=center>0,5</td>
    <td valign=middle align=center>4,72</td>
    <td valign=middle align=center>813</td>
    <td valign=middle align=center>5,81</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,5</td>
    <td valign=middle align=center>0,6</td>
    <td valign=middle align=center>4,75</td>
    <td valign=middle align=center>819</td>
    <td valign=middle align=center>5,80</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,5</td>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>4,77</td>
    <td valign=middle align=center>825</td>
    <td valign=middle align=center>5,78</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>0,25</td>
    <td valign=middle align=center>4,76</td>
    <td valign=middle align=center>946</td>
    <td valign=middle align=center>5,03</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>0,4</td>
    <td valign=middle align=center>4,75</td>
    <td valign=middle align=center>948</td>
    <td valign=middle align=center>5,01</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>0,5</td>
    <td valign=middle align=center>4,76</td>
    <td valign=middle align=center>949</td>
    <td valign=middle align=center>5,02</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>0,6</td>
    <td valign=middle align=center>4,75</td>
    <td valign=middle align=center>950</td>
    <td valign=middle align=center>5,00</td>
  </tr>
  <tr>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>4,76</td>
    <td valign=middle align=center>961</td>
    <td valign=middle align=center>4,95</td>
  </tr>
  <tr>
    <td valign=middle align=center>1</td>
    <td valign=middle align=center>0,25</td>
    <td valign=middle align=center>4,82</td>
    <td valign=middle align=center>1021</td>
    <td valign=middle align=center>4,72</td>
  </tr>
  <tr>
    <td valign=middle align=center>1</td>
    <td valign=middle align=center>0,4</td>
    <td valign=middle align=center>4,83</td>
    <td valign=middle align=center>1016</td>
    <td valign=middle align=center>4,75</td>
  </tr>
  <tr>
    <td valign=middle align=center>1</td>
    <td valign=middle align=center>0,5</td>
    <td valign=middle align=center>4,82</td>
    <td valign=middle align=center>1016</td>
    <td valign=middle align=center>4,74</td>
  </tr>
  <tr>
    <td valign=middle align=center>1</td>
    <td valign=middle align=center>0,6</td>
    <td valign=middle align=center>4,83</td>
    <td valign=middle align=center>1018</td>
    <td valign=middle align=center>4,74</td>
  </tr>
  <tr>
    <td valign=middle align=center>1</td>
    <td valign=middle align=center>0,75</td>
    <td valign=middle align=center>4,81</td>
    <td valign=middle align=center>1040</td>
    <td valign=middle align=center>4,63</td>
  </tr>
</table>