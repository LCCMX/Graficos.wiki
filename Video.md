# Mostrando video en vivo

Añadir e impostar la Liberia de video al principio del codigo

    import.processing.video.*

Declarar un objeto de captura 

    Capture video;

Inicializar el objeto en `setup()`
 
    setup(){
        size(340,240);
        video = new Capture(this,320,240,30);
    }

Que hay detrás de los argumentos de este constructor:

* **this** es un argumento autoreferencial, mas menos diría : "quiero capturar video y cuando la cámara capte una imagen alerta a este".

* **320** el ancho del video capturado por la cámara.

* **240** el alto.

* **30** el framerate deseado, 30 es bueno para mostrar movimiento completo en la pantalla

## Video disponible o evento

Al leer la imagen desde la cámara, hay dos estrategias. Las dos tienen el principio fundamental de que sólo queremos leer una imagen desde la cámara cuando un nuevo frame esta disponible para leerse:

### Video disponible

Checamos si la imagen esta disponible usando la función `available()`, regresándonos verdadero `true` o falso `false`, si hay imagen la función `read()` es llamada y el frame desde la cámara es leido en la memoria, siempre desde el loop `draw()`.

    void draw(){
        if(video.available()){
            video.read();
        }
    }

Mostramos la imagen del video `image(video,0,0);`

### Ejemplo

* [Ejemplo - Video 00](https://github.com/LCCMX/Graficos/blob/master/Processing/video/video00/video00.pde)
* [Ejemplo - Video 01](https://github.com/LCCMX/Graficos/blob/master/Processing/video/video01/video01.pde)

### Evento
La segunda estrategia es por medio del evento. Requerimos una función que ejecute cada cierto tiempo un evento, en video tenemos la opción de implementar la función `captureEvent()` la cual es llamada cada que un nuevo frame esta disponible desde la cámara. Esta función ocupa su propio bloque de código.

    void captureEvent(Capture video){
        video.read();
    }

Mostramos la imagen del video `image(video,0,0);`


# Video Grabado

En este caso podemos utilizar videos ya capturados, definimos un objeto Movie en lugar de Capture: 

    Movie movie

Inicializar objeto 

    void setup(){
        movie = new Movie(this, "laMovie.mov")
    }

Comenzar a reproducir el archivo `movie.play()` o `movie.loop()`

    movie.play(); 
    //movie.loop();

Leer frames desde el archivo, idéntico a como lo hacemos en captura:

    void draw(){
    if(movie.available()){
        movie.read()
        }
    }

o:

    void movieEvent(Movie movie){
        movie.read();
    }

y mostrar la imagen `image(movie,0,0);`

### Ejemplo

* [Ejemplo - Video 02](https://github.com/LCCMX/Graficos/blob/master/Processing/video/video02/video02.pde)
* [Ejemplo - Video 03](https://github.com/LCCMX/Graficos/blob/master/Processing/video/video03/video03.pde)

# Software Mirrors

Desarrollar software que manipule una imagen que este entrando en vivo por una cámara web es a lo que referimos como _espejo_, porque provee un reflejo digital del espectador. Processing es un ambiente excelente para hacer prototipos y experimentaciones con los software mirrors.

Comencemos con un ejemplo que capture una imagen de video a 320x240 pixeles y reendere 640x480.(2x2)

* [Ejemplo - Video 04](https://github.com/LCCMX/Graficos/blob/master/Processing/video/video04/video04.pde)
* [Ejemplo - Video 05](https://github.com/LCCMX/Graficos/blob/master/Processing/video/video05/video05.pde)
