# Clases

Es importante comprender los fundamentos de la programación, desde siempre hemos estado usando lo que hasta ahora vemos, lo nuevo es la manera de pensar y estructurar. Una nueva manera de organizar lo aprendido.

## Data y funcionalidad

Esto es lo que se conoce como OOP Programación orientada a objetos (Object Oriented Programming)

### ¿Qué es un objeto?

Un objeto es una cosa que tiene propiedades y puede hacer cosas. Las propiedades en los objetos son lo que conocemos como variables y las cosas que puede hacer son las funciones.

## ¿Qué es una clase?

Una clase es un template del objeto donde viene especificada información relacionada con ella y las instrucciones que se realizaran. 

## Escribiendo clases (Clases 00)

Incluye 4 elementos:

### Nombre

Es especificado por `class`, el nombre de la clase `ComoQuierasQueSeLlame` y luego brackets(los nombres de las clases tradicionalmente comienzan en mayúscula).

    class ComoQuierasQueSeLlame {
    //
    //
    }

### Data

La data es una colección de variables normalmente las llamamos instancias.

    class ComoQuierasQueSeLlame {
        int xPos, Ypos;
    //
    }

### Constructor

Es una función especial dentro de la clase que crea la instancia del objeto en sí. Es donde damos las instrucciones de cómo inicializar el objeto. 
Siempre tiene el mismo nombre de la clase y va seguido de dos paracentesis.

    class ComoQuierasQueSeLlame {
        int xPos, Ypos;
        ComoQuierasQueSeLlame(){
            Xpos = valor(1,2.98,random(),'s',"palabra");
            Ypos= valor(1,2.98,random(),'s',"palabra");
        }
    }

### Métodos

Estas son las funciones que vimos anteriormente, es donde se ejecutan instrucciones especificas.

    class ComoQuierasQueSeLlame {
        int xPos, Ypos;
        ComoQuierasQueSeLlame(){
            Xpos = valor(1,2.98,random(),'s',"palabra");
            Ypos= valor(1,2.98,random(),'s',"palabra");
        }
        NombreDeLaFuncion(){
        }
    }

### Nota
La clase existe en su propio bloque de código y se puede poner en cualquier parte del programa. Las variables establecidas dentro de la clase, solo son utilizadas por ella misma. Es decir se comportan como variables locales de la clase.

### Ejemplo

[Ejemplo - Clases 00](https://github.com/LCCMX/Graficos/blob/master/Processing/B%C3%A1sicos/clases/clases00/clases00.pde)

## Creando objetos (Clases 01)

En la primera linea de código o antes de `setup()` declaramos el objeto pensando en cómo lo hacemos con las variables. Solo que aquí el tipo dato es la clase, estos son catalogados como tipo dato complejo.

    Clase clase
    
    void setup(){....

### Inicializar el objeto

Dentro de `setup()` se inicializa el objeto. Nombre del objeto `clase`, seguido de un signo de `=` y por ultimo el nombre de la clase con paréntesis `Clase()`. 

    void setup(){
        size(600,600);
        clase = new Clase();
    }

### Llamada de funciones con objetos

Cuando el objeto va a ser llamado dentro de tu código para ejecutarse, es necesario utilizar el nombre del objeto `clase`, seguido de un `.`, la función o método que sera utilizado `método()`.

    clase.metodo();

En caso de que tu función/método utilice argumentos, solo tienes que especificar los valores en la llamada. De la siguiente manera:

      clase.metodo(variables(int,float,string,char,boolean),variables(int,float,string,char,boolean));`

### Ejemplo

[Ejemplo - Clases 01](https://www.openprocessing.org/sketch/655036)

## Argumentos del constructor

El constructor se puede condicionar para recibir argumentos que hacen de los objetos algo único.

    class Objeto{
    float ancho, altura;
    
    Objeto(float x, float y){
        ancho = x;
        altura = y;
        }
    }

Entonces cuando declaramos al objeto al inicio de `setup()`:

    void setup(){
        size(600,600);
        objeto = new Objeto(100,100);
        objeto1 = new Objeto(200,200);
    }

### Processing tabs.
 
Processing te da la posibilidad de estructurar tu código de forma mas ordenada con las pestañas/tabs, ahí puedes especificar tu clase sin tener que dejarlo en la misma pestaña. Solo tienes que ir aun lado del nombre de tu archivo y dar click en el triangulo blanco. Te aparecerá una ventanilla donde puedes crear tu pestaña.

### Ejemplo

[Ejemplo - Clases 02](https://www.openprocessing.org/sketch/655040)