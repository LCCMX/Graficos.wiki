# Mostrando video en vivo

Añadir e impostar la Liberia de video `import.processing.video.*`

Declarar un objeto de captura `Capture video;`

Inicializar el objeto en el setup() `video = new Capture(this,320,240,30);`

Que hay detrás de los argumentos de este constructor:

* **this** es un statement autoreferencial, mas menos diría : "quiero capturar video, y cuando la cámara capte una imagen alerta a este (this) applet"

* **320** el ancho del video capturado por la cámara.

* **240** el alto.

* **30** el framerate deseado. 30 es bueno para mostrar movimiento completo en la pantalla

Leer la imagen desde la cámara, hay dos estrategias, las dos tienen el principio fundamental de que sólo queremos leer una imagen desde la cámara cuando un nuevo frame esta disponible para leerse:
1. checamos si la imagen esta disponible usando la función `available()` , regresándonos verdadero o falso, si hay imagen la función `read()` es llamada y el frame desde la cámara es leido en la memoria, siempre desde el loop `draw()`.

`void draw(){if(video.available()){video.read()}}`

2.la segunda estrategia es por medio del evento:requerimos una función que ejecute cada cierto tiempo un cierto evento, en video tenemos la opción de implementar la función `captureEvent()` la cual es llamada cada que un nuevo frame esta disponible desde la cámara. Esta función ocupa su propio bloque de código.

`void captureEvent(Capture video){video.read();}`

mostramos la imagen del video `image(video,0,0)`

# Video Grabado

Un objeto Movie en lugar de Capture `Movie movie`

inicializar objeto `movie = new Movie(this, "laMovie.mov")`

Comenzar a reproducir el archivo `movie.play()` o `movie.loop()`

Leer frames desde el archivo, idéntico a como lo hacemos en captura 

`void draw(){if(movie.available()){movie.read()}}`

o:

`void movieEvent(Movie movie){movie.read();}`

y mostrar la imagen `image(movie,0,0)`

# Software Mirrors

Desarrollar software que manipule una imagen que este entrando en vivo por una cámara web es a lo que referimos como espejo, porque provee un reflejo digital del espectador. Processing es un ambiente excelente para hacer prototipos y experimentaciones con los software mirrors.

Comencemos con un ejemplo que capture una imagen de video a 80x60 pixeles y reendere 640x480.(8x8)
[video04]

