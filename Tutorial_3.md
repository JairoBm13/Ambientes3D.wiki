En esta sesión, se trabajo colaborativamente con [Santiago Beltrán](https://github.com/sbeltran10) del cual podrán encontrar su blog sobre _Oculus_ [aquí](http://sbeltran-oculusrift.blogspot.com.co/), esto debido a que nos quedaba más fácil compartir el espacio de trabajo en el laboratorio, por los tiempos de cada uno.

El propósito de esta sesión fue entender un proyecto de ejemplos que se encuentra en la Asset Store de _Unity_, llamado SampleVR. 

![SampleVR](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/SampleVR.PNG?raw=true)

Este proyecto posee una escena sobre una nave espacial que se mueve automáticamente para el frente, y se dirige la dirección con respecto a la inclinación en la cabeza sentida por el HDM (En este caso el _Oculus_), con una cámara en tercera persona. La gracia era ver como se tomaban los valores de dirección del _Oculus-, y como hacían cálculos con los que pudieran hacer de manera correcta la ubicación de la cámara y de la nave.

Se encontró el siguiente _script_, el cual consigue la información de rotación del HDM (un cuaternario), y con este se calculaban la distancia entre los diferentes objetos, la orientación entre ellos, etc:

![Script](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/ScriptMovimientoJugador.PNG?raw=true)

Me puse a revisar la documentación oficial de estas clases e interfaces, y esta fue la que encontré: 

![Documentación](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/DocumentationVR.PNG?raw=true)

A esta escena se le hizo una modificación para que fuera en primera persona, y esta es la escena original:

[Video implantación original](https://www.youtube.com/watch?v=a4ypNC2ASvI).

Y esta es la modificación para que la cámara fuera en primera persona, usando el siguiente script:

![ScriptCamara](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/ScriptCamaraInterna.PNG?raw=true)

[Video Modificacioó](https://www.youtube.com/watch?v=Hv7IRR8pd4E)

Finalmente, se empezó la implementación de esto en el anterior proyecto (Rollbal) con el objetivo de poder mover de esta forma a la bola, y luego construir un laberinto para recorrer en silla de ruedas.

![Laberinto](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/Miproyecto.PNG?raw=true)