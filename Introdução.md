## Perceptron

Para entender o conceito de Deep Learning antes é necessário entender o funcionamento das Redes Neurais Artificiais (RNA). Existem diversos tipos de RNA. Os fundamentos dessa tecnologia estão relacionados com o _perceptron_ [1]. Um _perceptron_, assim como um neurônio natural, possui várias entradas e uma única saída. No neurônio natural as entradas são chamadas de dendritos e a saída de axônio. No sistema nervoso central de um ser vivo, os axônios estão ligados aos dendritos de outros neurônios, formando a rede neural. No sistema nervoso periférico os dendritos estão ligados a sensores e os axônios a atuadores. Dessa forma os dendritos coletam dados do corpo e os axônios emitem sinais de controle ao corpo, de acordo com o resultado obtido pela rede neural.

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

<p align="center">
![](https://www.hiit.fi/u/ahonkela/dippa/img191.gif)

**Figura 1** Esquema de um _perceptron_ [3].
</p>

O bias é um valor fixo, podendo ser alterado apenas o peso (w<sub>0</sub>) durante o aprendizado. O objetivo principal do bias é inserir a possibilidade de transladar o hiperplano que separa as categorias classificadas pelo _perceptron_. A Figura 2 ilustra a utilização do bias.

<p align="center">
![](http://www.mathworks.com/help/nnet/ug/percept_percla.gif)

**Figura 2**  O hiperplano transladado pelo bias [2].
</p>

O limiar de ativação (Θ) é utilizado para filtrar sinais de entrada de pequena ordem. Ao subtrair esse valor do somatório, o _perceptron_ garante que apenas valores acima do limiar poderão ativar o sinal de saída.

A função de ativação é a responsável por converter o potencial de ativação (domínio) no sinal de ativação (imagem). Seu principal objetivo é funcionar como uma regra que, caso satisfeita, o neurônio é ativado. Sem ela, o sinal de ativação não seria discreto e reduziria a capacidade de generalização do _perceptron_.

O problema do OR é um dos problemas mais triviais de classificação. Trata-se da separação linear de duas classes binárias. Para resolução desse problema, um perceptron é suficiente. A Figura 3 apresenta um histórico de treinamento de um perceptron com duas entradas, taxa de aprendizagem em `0.5`, pesos iniciais em `[0.3192, 0.3129]` e bias em `-0.8649`. Como é possível observar, o perceptron converge (consegue classificar) com 3 épocas (tentativas). Cada gráfico apresenta uma época no treinamento. Assim, é possível observar que com o passar das épocas a linha que divide as classes vai se deslocando para a posição correta. Quando a linha está em uma posição que seja suficiente para separa as classes, o algoritmo para.

<p align="center">
![](https://github.com/otaviocx/disciplina-tarp/raw/master/capturaOR2.png)

**Figura 3**  Treinamento de um perceptron para classificação do OR em duas entradas com taxa de aprendizagem 0.5.
</p>

A Figura 4 apresenta o resultado de aplicação do mesmo algoritmo do perceptron para classificação do OR, todavia, com taxa de aprendizagem `1.0`. É possível observar que agora o perceptron converge em apenas 2 épocas. Nota-se que o deslocamento da linha de separação das classes é mais rápido. Logo, quanto maior a taxa de aprendizagem, maior será o deslocamento da linha de separação. Se a taxa for muito alta, o deslocamento poderá ser maior do que o necessário impedindo que o perceptron convirja (chegue à uma solução para classificação).

<p align="center">
![](https://github.com/otaviocx/disciplina-tarp/raw/master/capturaOR2.png)

**Figura 4**  Treinamento de um perceptron para classificação do OR em duas entradas com taxa de aprendizagem 1.0.
</p>

Quando os pesos iniciais são alterados, a classificação começa de maneira diferente. O algoritmo de aprendizagem garante que o perceptron chegue em uma separação correta das classes. A Figura 5 apresenta as épocas com pesos em `[0.6640, 0.1731]`. Nota-se que existe mais de uma solução para o problema.

<p align="center">
![](https://github.com/otaviocx/disciplina-tarp/raw/master/capturaORrand.PNG)

**Figura 5**  Treinamento de um perceptron para classificação do OR em duas entradas com taxa de aprendizagem 1.0 e pesos `[0.6640, 0.1731]`.
</p>

[1] http://web.csulb.edu/~cwallis/artificialn/History.htm 

[2] http://www.mathworks.com/help/nnet/ug/perceptron-neural-networks.html

[3] https://www.hiit.fi/u/ahonkela/dippa/node41.html