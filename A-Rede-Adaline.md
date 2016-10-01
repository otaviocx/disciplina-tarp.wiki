== Adaline ==

ADALINE é uma sigla para _Adaptative Linear Neuron_. Trata-se de uma rede neural também de apenas uma camada, baseada na _perceptron_. A diferença essencial da rede _Adaline_ para a _Perceptron_ é que o aprendizado é realizado através da correção dos erros com base no somatório ponderado das entradas (denotado por `u` na descrição acima e também como `net` em algumas referências) e não com base na saída da função de ativação. Na _Adaline_ é realizada uma regressão linear através do gradiente descendente em relação a W (vetor de  pesos). O gradiente é utilizado para calcular o erro quadrático médio que no caso da _Adaline_ é dados por: 

`E(w) = 1/2 * ∑^L^~i=1~(d^k^-u^k^)^2^`

como:

`u = (∑^n^~i=0~ x~i~ * w~i~) - Θ`

tem-se:

`E(w) = 1/2 * ∑^L^~i=1~(d^k^-(∑^n^~i=0~ w~i~x~i~^k^ - Θ))^2^`

sabe-se que `ΔE = -∂E(w)/∂(w)`, logo `ΔE = -∂1/2 * ∑^L^~i=1~(d^k^-u^k^)^2^ / ∂w~i~^k^ = -(d^k^-u^k^)X~i~∂u^k^ / ∂w~i~^k^`
assim `Δw~i~^k^ = -(d^k^-u^k^)x~i~` logo `w~t+1~ = w~t~ + η(d^k^-u^k^)x~i~^k^`

*Questão*: Independente dos valores inicias assumidos para o vetor de pesos do Adaline, uma mesma configuração final para w (final) será sempre obtida após a sua convergência?

Não. De fato, por mais próximo que sejam os valores de w, eles serão diferentes. A função sigmoide pode ser considerada como uma versão contínua da função degrau, que é discreta. Para o Adaline é necessário usar funções de ativação como a sigmoide (continua). O erro quadrático é calculado a partir do gradiente. A função sigmoide aproxima rapidamente dos valores possíveis da função degrau. Todavia, nunca atingirá tais valores.

A Figura 5 apresenta algumas épocas (iterações) para os mesmos valores iniciais de pesos e bias propostos anteriormente na rede _perceptron_: `w~1~ = 0.3192, w~2~ = 0.3129, b = -0.8649`. A rede converge com os valores apresentados na Tabela 1.  A Figura 6 apresenta o mesmo problema (OU) sendo classificado a partir de pesos e bias iniciais diferentes. Nesta imagem os valores iniciais são:  `w~1~ = -1.99743119, w~2~ = -0.38048251, b = 2.0`. A Tabela 2 apresenta os valores após convergência. 

image::https://github.com/otaviocx/disciplina-tarp/raw/master/adalineFixo.png[]
*Figura 5* - Épocas para o treinamento da rede Adaline

|===
|Variavel|Valor|Descrição

|*`I~c~`*
|912
|Iteração (época) em que convergiu.

|*`w~1~`*
|11.31823587
|Valor final do peso `w~1~`.

|*`w~2~`*
|11.32258305
|Valor final do peso `w~2~`.

|*`b`*
|-5.19777313318
|Valor final do bias.

|*`E~total~`*
|9.99471090216e-06
|Erro quadrático apresentado pela rede para o problema OU. Converge se menor que 10^-5^.

|*`ΔE`*
|2.20041363127e-08
|Variação do erro atual para o erro anterior (`E~total~^t-1^ - E~total~^t^`).  Converge se menor que 10^-9^.

|===
*Tabela 1* - Dados após convergência. Épocas conforme Figura 5.

image::https://github.com/otaviocx/disciplina-tarp/raw/master/adalineRandom.png[]
*Figura 6* - Épocas para o treinamento da rede Adaline. Pesos Iniciais diferentes dos da Figura 5.

|===
|Variavel|Valor|Descrição

|*`I~c~`*
|917
|Iteração (época) em que convergiu.

|*`w~1~`*
|11.31770115
|Valor final do peso `w~1~`.

|*`w~2~`*
|11.32207085
|Valor final do peso `w~2~`.

|*`b`*
|-5.19751026354
|Valor final do bias.

|*`E~total~`*
|9.99994264319e-06
|Erro quadrático apresentado pela rede para o problema OU. Converge se menor que 10^-5^.

|*`ΔE`*
|2.20214171141e-08
|Variação do erro atual para o erro anterior (`E~total~^t-1^ - E~total~^t^`).  Converge se menor que 10^-9^.

|===
*Tabela 2* - Dados após convergência. Épocas conforme Figura 6.

É possível observar que para a rede Adaline são necessárias muito mais épocas. Todavia, o resultado sempre converge em uma classificação ótima, diferente do perceptron, no qual, é suficiente que a classificação seja feita. Nota-se que a pesar de valores iniciais diferentes, a rede converge para uma mesma solução ótima. Assim, pode-se dizer que a rede Perceptron apresentará inúmeras possibilidades diferentes de classificação para o mesmo problema (não necessariamente boas). Em contra partida, a rede Adaline irá convergir sempre para a mesma solução ótima.