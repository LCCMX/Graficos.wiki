# Funciones


Las funciones son llamadas también "procedimientos” o “métodos” o “subrutinas”. El término que usamos nosotros es el de funciones, sin embargo en otros lenguajes pueden referirse como procedimientos, en Java específicamente el término correcto es “método”.

## Modularidad


Processing nos permite crear visuales interesantes con pocas líneas de código, pero conforme nos aproximamos a proyectos más complejos, tales como aplicaciones en red o procesamiento de imagen, necesitaremos escribir ya bastantes líneas, cientos.

Las funciones son el medio para tomar partes del programa y separarles en piezas modulares, facilitando la lectura del código y su revisión.

    
## Declarar, definir y llamar una función (función 00)

### Definir una función.

Definir una función le podemos llamar también declaración, consta de tres partes: **tipo de retorno**, _nombre de la función_, **argumentos**.

    returnType  functionName (arguments) {
    //código del cuerpo de la función`
    }

### Llamar una función.
Dentro del sketch, en la parte de `draw()` es necesario llamar a la función para que se ejecute.

` functionName();`

### Ejemplo

[Ejemplo - Función 00](https://www.openprocessing.org/sketch/654387)

## Argumentos (funciones 01,02,03,04,05)
  
Las funciones tienen más a cargo que sólo romper un programa en pedazos.

Los argumentos (o “parámetros”) son valores que se “pasan ” a una función.

Un argumento es una declaración simple de variable dentro del paréntesis de la definición en la función, la cual es una variable local. 

`returnType  functionName (arguments)`

Los argumentos nos facilitan el camino para funciones más flexibles y usables. 

Cosas Para Recordar:
* Debemos pasar el mismo número de parámetros que el definido en la función. 
* El parámetro debe ser del mismo tipo dato que el declarado. 
* El valor puede ser literal(20,16 ,34, etc), una variable(x,y,etc) o el resultado de una expresión(random(10), 8+3, etc).
* Los argumentos son variables locales para una función y sólo son accesibles dentro de la función misma.

### Ejemplos

* [Ejemplo - Función 01](https://www.openprocessing.org/sketch/654400)
* [Ejemplo - Función 02](https://www.openprocessing.org/sketch/654408)
* [Ejemplo - Función 03](https://www.openprocessing.org/sketch/654415)
* [Ejemplo - Función 04](https://www.openprocessing.org/sketch/654418)
* [Ejemplo - Función 05](https://www.openprocessing.org/sketch/654434)

## Regresar un valor (función 06)

Todas las funciones que hemos usado hasta ahora no tienen una tipo de retorno, eso es lo que significa void.

En el caso que hemos usado de `_random()_`, este último nos genera un  valor el cual nos regresa, que es de tipo decimal(float).

Por lo tanto si queremos escribir una función que nos de un valor de retorno en lugar de empezar con void empezamos con el tipo de dato que la función debe regresar(int,float,String,etc), y para que esto suceda debemos escribir el statement return:

    return  valueToReturn;

De no hacerlo obtendremos un error.

### Ejemplo

* [Ejemplo - Función 06](https://www.openprocessing.org/sketch/654445)