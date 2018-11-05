# clases

Es importante comprender que no entramos en otra manera que altera los fundamentales de la programación, desde siempre hemos estado usando lo que hasta ahora vemos, lo nuevo es la manera de pensar y estructurar. una nueva manera de organizar lo aprendido.

## Data y funcionalidad

Esto es lo que se conoce como OOP Programación orientada a objetos (Object Oriented Programming)

### ¿Qué es un objeto?

un objeto es una cosa que tiene propiedades y puede hacer cosas
Las propiedades en los objetos son lo que conocemos como variables
y las cosas que puede hacer son las funciones

## ¿Qué es una clase?

Una clase es un template del objeto

## Escribiendo clases (clases00)

Incluye 4 elementos:

### Nombre

es especificado por “class ComoQuierasQueSeLLame”, y luego brackets
los nombres de las clases tradicionalmente comienzan en mayúscula.

### Data

La data es una colección de variables
normalmente las llamamos instancias

### Constructor

es una función especial dentro de la clase que crea la instancia del objeto en sí
Es donde damos las instrucciones de cómo setear el objeto
Siempre tiene el mismo nombre de la clase y se invoca usando el operador new

### Métodos

estas son las funciones que vimos anteriormente
La clase existe en su propio bloque de código y se puede poner en cualquier parte del programa

## Creando objetos (clases01)

Declaramos el objeto pensando en cómo la hacemos con las variables

`Clase clase`

Solo que aquí el tipo dato es la clase, son catalogados como tipo dato complejo.

### Inicializar el objeto

`clase = new Clase();`

usamos el objeto de la siguiente manera:

llamamos a las funciones:

        `variableName.objectMethod(MethodArguments);`


        clase.dibuja()

     `  clase.avanza();`

## Processing tabs.
 
Todo esto se puede poner en un solo programa vía las tabs

## Argumentos del constructor

el constructor se puede condicionar para recibir argumentos que hacen de los objetos que se crean algo único.

   ` Objeto(float x, float y){`
    `pos = x;`
    `altura = y;`
    `}`

Entonces cuando llamamos al objeto podemos:

`    objeto(100,100);`
    `objeto1(200,200);`

