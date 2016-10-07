O algoritmo _backpropagation_ é utilizado em conjunto com o gradiente descendente para a retro-propagação do erro no cálculo dos pesos. Com ele é possível recalcular os pesos em uma rede multicamadas de forma a minimizar o erro quadrático. Mesmo que os pesos sejam iniciados todos zerados, o algoritmo _backpropagation_ em conjunto com o cálculo do gradiente descendente irá aproximar os valores de saída ao desejado, alterando seus valores. Ou seja, irá convergir para um mínimo local. 

A Figura 1 apresenta o histórico de erros obtidos em cada época em uma rede com duas camadas e dois neurônios em cada camada. É possível observar que o erro é reduzido rapidamente nas primeiras épocas. Ao passo que em épocas mais avançadas, o delta do erro é bem menor, caracterizando a convergência.


Figura 1 - Histórico de erros no treinamento de uma rede _Perceptron_ multcamadas