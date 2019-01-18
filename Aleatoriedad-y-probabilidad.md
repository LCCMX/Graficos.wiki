# Random

Es una funcion dentro de processing, se encarga de generar números aleatorios con una distribución uniforme. Esto es si le pedimos que genere números entre 0 y 9, 0 saldrá 10% del tiempo, etc. 

    int r = int(random(0,9));
    //resultado
    r = 2

Este tipo de funciones de aleatoriedad las llamamos _pseudo-random_, es una función matemática que simula lo aleatorio.

### Ejemplo

[Ejemplo - Random 00](https://www.openprocessing.org/sketch/655292)

## Probabilidad

Con unos pocos trucos podemos cambiar la manera es que se usa `random` y generar una distribución no uniforme y tener probabilidades de que ciertos eventos ocurran.

Dado un sistema con un cierto numero de salidas posibles, la probabilidad de que ocurra un evento es el numero de salidas que califican para dicho evento dividido por el numero total de posibles salidas.

Pensemos en una moneda que se tira al aire, solo tiene dos posibles salidas: águila o sol, esto significa que la posibilidad de que sea **sol** (el evento) es 1 dividido entre **2** (salidas), por tanto su probabilidad es del 50%.

    Sol / Las dos caras de la moneda = 1 / 2 = 0.5 * 100% = 50% de probabilidad que salga sol

También podemos calcular la probabilidad de que eventos múltiples ocurran en una secuencia. Por ejemplo la probabilidad de que sea sol al tirar al aire la moneda tres veces seguidas es:

     (1/2)*(1/2)*(1/2) = 1/8 = 0.125

En otras palabras la moneda tiene la posibilidad de ser sol es de  1 a 8 veces.

### Probabilidad en código

Una estrategia par aplicar probabilidad mediante el uso de la función `random` es llamarlo con valores entre 0 y 1, y solo permitir que el evento suceda si el numero que resulta se encuentra en cierto rango. Ejemplo:

    float prob = 0.10; //probabilidad del 10%`
    float r = random(1);
    if(r < prob){} //Si(r es menorque prob) <--este código solo sera ejecutado el 10% de las veces

La misma técnica aplica a múltiples salidas:

    Salida A = 60%
    Salida B = 10
    Salida C = 30% 

### Ejemplo

[Ejemplo - Probabilidad 00](https://www.openprocessing.org/sketch/655290)