#### Obs: Antes de iniciar todos os testes se faz necessário executar o guia prático "Emulando a rede celular" previamente fornecido no EnunciadoTP2. Todos os desenvolvimentos e testes foram testados no Ubuntu 14.04 LTS e com o codigoexemplo fornecido.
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

<p align="justify">
A Tabela 1 demonstra o resultado de todas as 15 simulações em cada janela fixa pré determinada. Conforme descrito acima, a janela fixa 10 obteve a maior potência entre as demais. Nesta etapa o valor de (timeout) pelos ACKs permaneceu fixo em 1 segundo (1000 ms).
</p>

<p align="center">
<img width="580" height="600" src="https://github.com/cainapassos/TP2/blob/master/exercicioA/outputs/tabela1A.png">
</p>
<p align="center">
<b>Tabela 1 - Resultado de todas as 15 Simulações x Janela Fixa (Throughput - Delay - Power)</b>
</p>

***
## Exercício de aquecimento B [40%]: Implemente um esquema AIMD Simples.
***
### O algoritmo para implementação do AIMD simples, assim como a fórmula utilizada, seguiram as dicas do link abaixo.

`<Stanford Congestion-Control Contest>`: http://web.stanford.edu/class/cs244/pa1.html

   
<p align="justify">
O principal objetivo do controle de congestionamento é aumentar/diminuir a taxa de transmissão (tamanho da janela), verificando a largura de banda utilizável, evitando que ocorra alguma perda. A política de aumento aditivo pode, por exemplo, aumentar a janela de congestionamento em um valor fixo a cada RTT. Quando o congestionamento é detectado, o transmissor diminui a taxa de transmissão por um fator multiplicativo, por exemplo, diminuir a janela de congestionamento pela metade após a perda.
</p>
<p align="justify">
AIMD (<b>A</b>dditive <b>I</b>ncrease/<b>M</b>ultiplicative <b>D</b>ecrease) requer um sinal binário de congestionamento. Mais frequentemente, a perda de pacotes serve como sinal, a diminuição multiplicativa é acionada quando um tempo limite ou mensagem de confirmação indica que um pacote foi perdido. Sendo assim, o algoritmo padrão do AIMD pode ser descrito em duas etapas.
</p>
<p align="justify">
1. <i>slow start</i>: Esta etapa é utilizada no começo de uma transmissão, onde o tamanho da janela cresce exponencialmente até atingir um limite <i>ssthresh</i>, após esse período o algoritmo entra em estado de <i>congestion avoidance</i>; 
</p>
<p align="justify">
2. <i>congestion avoidance</i>: Esta etapa é responsável por fazer com que o tamanho da janela cresça de forma mais lenta.
</p>
<p align="justify">
Para o desenvolvimento do algoritmo foi necessária a utilização de dois parâmetros, <i>alfa</i> e <i>beta</i>, <i>alfa</i> representa o valor aditivo no tamanho da janela de congestionamento, essa adição ocorre em duas situações, quando a execução se encontra em período <i>slow start</i>, ou quando o AIMD entra em período de <i>congestion avoidance</i>, o parâmetro <i>beta</i> representa o valor multiplicativo, sendo utilizado nos casos onde um congestionamento é detectado. A Figura 3 ilustra a fórmula matemática para o desenvolvimento do AIMD, onde <i>w(t)</i> é o tamanho da janela de congestionamento, <i>a</i> é o valor aditivo quando não existe congestionamento e <i>b</i> é o valor multiplicativo quando um congestionamento é detectado.  
</p>   
<p align="center">
  <img width="500" height="80" src="https://github.com/cainapassos/TP2/blob/master/exercicioB/fcwnd.png">
</p>
<p align="center">
<b>Figura 3 - Fórmula AIMD simples</b>
</p>
<p align="justify">
A implementação do AIMD não apresentou grandes benefícios para o ganho de potência, porém, a técnica garante uma  melhor utilização do canal quando há competição pelo link com outros fluxos, além disso, é possível afirmar que, o melhor resultado foi obtido quando o valor de <i>alfa</i> é setado com seu menor valor, implicando em uma menor adição do tamanho da janela de congestionamento. A Tabela 2 apresenta os resultados das simulações com os respectivos valores de <i>alfa</i> e <i>beta</i>. Nesta etapa o valor de (timeout) pelos ACKs permaneceu fixo em 1 segundo (1000 ms).
</p>
<p align="center">
  <img width="400" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioA/outputs/tabela1.png">
</p>
<p align="center">
<b>Tabela 2 - Valores AIMD Simples com timeout padrão (1000ms)</b>
</p>

***
## Exercício D [50%]: Tente diferentes abordagens e trabalhe para maximizar a potência
***

<p align="justify">
Na etapa de utilizar diversas abordagens para efetuar a maximização da potência, foram efetuadas duas propostas.
</p>

### Proposta 1 - Alteração AIMD

`<Link da primeira proposta [exercicioDE1]>` https://github.com/cainapassos/TP2/tree/master/exercicioDE1

<p align="justify">
Nesta proposta, foi utilizado o código AIMD descrito anteriormente, assim como os valores pré estabelecidos de <i>alfa</i> e <i>beta</i>. A alteração ocorreu no tempo de <i>timeout</i>, de 1 segundo para 80ms. Os resultados de cada simulação podem ser verificados na Tabela 3.  
</p>

<p align="center">
  <img width="400" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioDE1/tabela3.png">
</p>

<p align="center">
<b>Tabela 3 - Atualização AIMD Simples com timeout para (80ms)</b>
</p>

<p align="justify">
Com a alteração do <i>timeout</i> de 1 segundo para 80ms, houve uma grande melhora na maximização da potência. Analisando a tabela é possível verificar que o menor ganho de potência é superior ao maior valor na implementação do AIMD simples do exercício B.   
</p>

### Proposta 2 - Alteração de uma Implementação BBR

`<Link da Segunda proposta [exercicioDE1] > `https://github.com/cainapassos/TP2/tree/master/exercicioDE2

<p align="justify">
Nesta proposta, foi utilizado o código disponível em <a target="resource window" href="https://github.com/greghill/koho_cc">[Codigo Utilizado]</a>. O código faz a implementação do controle de congestionamento BBR - <b>B</b>ottleneck <b>B</b>andwidth and <b>R</b>ound-trip propagation. 
</p>
<p align="justify">
Embora a maioria dos algoritmos de controle de congestionamento sejam baseados em perda, eles dependem da perda de pacotes como um sinal para taxas menores. O algoritmo BBR utiliza a máxima largura de banda e o RTT em que a rede forneceu o último <i>flight</i> de pacotes de dados de saída para criar um modelo explícito da rede. Cada reconhecimento (ACK) cumulativo ou seletivo de entrega de pacotes produz uma amostra de taxa que registra a quantidade de dados entregues durante o intervalo de tempo entre a transmissão de um pacote de dados e a confirmação desse pacote.
</p>
<p align="justify">
Algumas alterações foram adicionadas no código, como, valor inicial, mínimo, máximo, valor adicional e o valor de decremento da janela de congestionamento, o valor fixo do <i>timeout</i>. adicionado a opção de reenviar o datagrama após o limite do <i>timeout</i>.         
</p>
<p align="justify">
Após as alterações informadas acima, foi efetuada a simulação com uma série de 22 repetições. O resultado de cada simulação pode ser visualizado na Tabela 4. Com a utilização do BBR, houve uma grande melhora na maximização da potência, e uma considerável utilização da largura da banda. 
</p>

<p align="center">
  <img width="300" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioDE2/output/Tabela4.png">
</p>
<p align="center">
<b>Tabela 4 - Resultados das simulações com adaptação do BBR</b>
</p>

<p align="justify">
A Figura 4, ilustra a variação da potência entre as 22 simulações realizadas.
</p>
<p align="center">
  <img width="600" height="480" src="https://github.com/cainapassos/TP2/blob/master/exercicioDE2/output/plot.png">
</p>
<p align="center">
<b>Figura 4 - Variação da potência</b>
</p>

***
## Exercício E [0%]: Escolha um nome legal para o seu esquema!
***
BATMAN
