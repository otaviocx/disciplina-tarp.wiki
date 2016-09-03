Para entender o conceito de Deep Learning antes é necessário entender o funcionamento das Redes Neurais Artificiais (RNA). Uma RNA é formada por uma ou mais camadas de neurônios artificiais ou _perceptrons_ [1]. Um _perceptron_, assim como um neurônio natural, possui várias entradas e uma única saída. No neurônio natural as entradas são chamadas de dendritos e a saída de axônio. No sistema nervoso central de um ser vivo, os axônios estão ligados aos dendritos de outros neurônios, formando a rede neural. No sistema nervoso periférico os dendritos estão ligados a sensores e os axônios a atuadores. Dessa forma os dendritos coletam dados do corpo e os axônios emitem sinais de controle ao corpo, de acordo com o resultado obtido pela rede neural.

Um _perceptron_ é composto pelas seguintes partes:
* Entradas (X = {x<sub>1</sub>,x<sub>2</sub>,x<sub>3</sub>,...,x<sub>n</sub>})
* Pesos (W = {w<sub>1</sub>,w<sub>2</sub>,w<sub>3</sub>,...,w<sub>n</sub>})
* Limiar de ativação (Θ)
* Bias (x<sub>0</sub>) e o peso do bias (w<sub>0</sub>)
* Combinador linear (∑) - dado por ( ∑<sub>i=0</sub><sup>n</sup> x<sub>i</sub> * w<sub>i</sub> ) - Θ 
* Potencial de ativação (u) - resultado do somatório 
* Função de ativação g(u)
* Sinal de Saída (y)

A Figura 1 ilustra como as partes de um _perceptron_ o integram.

![](https://www.hiit.fi/u/ahonkela/dippa/img191.gif)

**Figura 1** Esquema de um _perceptron_ [3].

O bias é um valor fixo, podendo ser alterado apenas o peso (w<sub>0</sub>) durante o aprendizado. O objetivo principal do bias é inserir a possibilidade de transladar o hiperplano que separa as categorias classificadas pelo _perceptron_. A Figura 2 ilustra a utilização do bias.

![](http://www.mathworks.com/help/nnet/ug/percept_percla.gif)

**Figura 2**  O hiperplano transladado pelo bias [2].

O limiar de ativação (Θ) é utilizado para filtrar sinais de entrada de pequena ordem. Ao subtrair esse valor do somatório, o _perceptron_ garante que apenas valores acima do limiar poderão ativar o sinal de saída.

A função de ativação é a responsável por converter o potencial de ativação (domínio) no sinal de ativação (imagem). Seu principal objetivo é funcionar como uma regra que, caso satisfeita, o neurônio é ativado. Sem ela, o sinal de ativação não seria discreto e reduziria a capacidade de generalização do _perceptron_.

[1] http://web.csulb.edu/~cwallis/artificialn/History.htm 

[2] http://www.mathworks.com/help/nnet/ug/perceptron-neural-networks.html

[3] https://www.hiit.fi/u/ahonkela/dippa/node41.html