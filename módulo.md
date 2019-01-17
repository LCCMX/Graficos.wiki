## Operador módulo

Se escribe con el signo de porcentaje ´%´; es un concepto bastante sencillo y es sumamente útil para mantener un numero dentro de cierto límite (una forma en la pantalla, un índice de valor dentro de un arreglo).

Módulo calcula el residuo de la división entre 2 números (funciona tanto en enteros como decimales), ejemplo:

    12 dividido entre 5 es 2 residuo 2, esto es 5 * 2 + 2 = 10 + 2 = 12.

Entonces:

    12 módulo 5 es igual a 2 || 12 % 5 = 2

Lo podemos usar, por ejemplo para hacer un contador que cíclicamente regrese a cero, reemplazando este código:

    x = x+1; 
    if(x >= limite){
        x = 0;
    }

Por este:

    x = (x + 1)%limite

* [Ejemplo - Modulo 00](https://www.openprocessing.org/sketch/655268)
* [Ejemplo - Modulo 01](https://www.openprocessing.org/sketch/655272)
* [Ejemplo - Modulo 02](https://www.openprocessing.org/sketch/655274)
* [Ejemplo - Modulo 03](https://www.openprocessing.org/sketch/655286)
* [Ejemplo - Probabilidad 00](https://www.openprocessing.org/sketch/655290)
* [Ejemplo - Random 00](https://www.openprocessing.org/sketch/655292)

