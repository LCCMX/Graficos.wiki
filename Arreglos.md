# Arreglos
## ¿Qué es un arreglo?
Nos permite contener en un sólo elemento una _lista_ de variables.
Un programa requiere múltiples instancias de datos similares, en esos casos los arreglos nos vienen como anillo al dedo.
El tener una lista de variables nos es útil de dos principales maneras:
1. la lista guarda los elementos y permite localizarlos
2. la lista guarda el orden de los mismos

**El orden de la información es tan importante como la información misma**

Cada elemento de la lista posee un _índice_ único, un valor de tipo entero que designa la posición en la lista.
En todos los casos el nombre del arreglo refiere a la lista como un todo, mientras que cada elemento puede ser accesado por medio de su posición.

## Declarar y crear un arreglo
Los arreglos se declaran de la misma manera que las variables, sólo que se ven un tanto distintos por el uso de brackets vacíos:

    int [] arrayOfInts;

Esto indica que "arrayOfInts" almacenara una lista de enteros.

Una propiedad fundamental de los arreglos es que son de un tamaño específico, **y una vez que definimos el tamaño no puede ser modificado**

Creamos el arreglo en el momento que definimos el tamaño:

    int[] arrayOfInts = new int [42];

## Inicializando un arreglo

Nos referimos a cada elemento en el arreglo individualmente especificando su índice, empezando con el cero para la primer posición en la lista

    nombreArreglo[índice] = valor guardado;
    nombreArreglo[0] = 8;
    nombreArreglo[1] = 3;

Otra manera es escribir la lista de valores dentro de llaves separados por comas:

    int[] arreglo = {1,5,8,40};

Por lo regular es difícil encontrar este tipo de inicialización en los programas, ya que usamos los arreglos para ahorrarnos lineas de código, como el acceso a mas de 100 elementos. En vez de escribir `nombreDelArreglo[0] = valor`, la solución es iterar los elementos del arreglo por medio de un loop.

    for (int n = 0; n < 100; n++){
        valores[n]= random(0,10);
    }

### Ejemplo

[Ejemplo - Arreglos 00](https://www.openprocessing.org/sketch/655068)

Aquí tenemos mil lineas de código con un valor diferente cada una, sin embargo queda un problema referente a casos de programación real y es el hecho de que el numero 1000 es un numero puesto por nosotros; para esto podemos acceder al tamaño del arreglo de manera dinámica por medio de la propiedad _length_ la cual posee cada arreglo `nombreDelArreglo.length`, quedando así:

    for (int n = 0; n < values.length; n++){
        valores[n]= random(0,10);
    }

### Ejemplo

* [Ejemplo - Arreglos 01](https://www.openprocessing.org/sketch/655072)
* [Ejemplo - Arreglos 02](https://www.openprocessing.org/sketch/655079)
* [Extra - Ball Array](https://www.openprocessing.org/sketch/655089)
* [Extra - Beaty Array](https://www.openprocessing.org/sketch/655093)