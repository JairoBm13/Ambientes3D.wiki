Encontré el siguiente tutorial "[Tutorial: Build a Simple VR Unity Game](https://developer3.oculus.com/documentation/game-engines/latest/concepts/unity-tutorial-rollaball-intro/)" con el cual entendí como desarrollar un juego simple en unity y pasarlo a VR con _Oculus_. 

Para poder utilizar contenido creado en _Unity_ enn Vr solo es necesario hacer lo siguiente.

1. Abrir la configuración del reproductor de _Unity_.

![Player Settings](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/UnityPlayerSettings.png?raw=true)

2. En el inspector aparecerá la configuración, en esta buscar la pestaña de "_Other settings_". 

![Other Settings](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/PlayerSettings.PNG?raw=true)

3. En esta pestaña solo es necesario activar el check de "_Virtual reallity supported_".

![VR Supported](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/VRsupported.PNG?raw=true)

Ya con eso e juego puede ser corrido en _Oculus_. 

Hay un [video](https://youtu.be/1LLvG2ugdp4) del juego, pero no he terminado la edición. Adicional a eso empecé a leer tutoriales/guias de buenas practicas para desarrollar para VR.

Se verificó el uso de cámara fija y cámara libre dentro de la esfera, en primera persona.

Esta guia se puede encontrar [acá](https://developer3.oculus.com/documentation/intro-vr/latest/concepts/book-bp/).

Resumiendo pude encontrar lo siguiente: 

Es recomendable usar _Shaders_ diseñados para _Oculus_, así como usar antialiasing o supersampling, para evitar cansancio en los ojos. Dado que la experiencia de VR requiere que el usuario pueda mover la cabeza (y con eso el punto de vista) es necesario que no existan pantallas fijas (imágenes fijas). 
Es importante que por mucho, solo tarde 20 milisegundos en actualizar la imagen dependiendo del movimiento, y para eso se puede usar el test de latencia que viene con el SDK, así como el predictive tracking (que ayudará generar imágenes a partir de las anteriores y el cual debe ser optimizado  para cada caso particular).

No es necesario tener un render con alta resolución la imagen para cada ojo, pero no se debe modificar la resolución de las pantallas. Bajando la resolución del render se mejora la tasa de cuadros por segundo. 

El movimiento de las cámaras (2 cámaras, una por cada ojo) se dee hacer usando _Position Tracker SDK_, y en caso de interrumpir el juego (una escena o un menú de pausa) aun se debe poder mover al rededor el punto de vista. 

Como se menciono anteriormente, se deben usar dos cámaras, esto es para trabajar de acuerdo al IPD (Interpupillar distance). Cada una de estas cámaras deben respetar la ICD (Inter Camera Distance). Los objetos que queden en primer plano (super enfocados) deben estar entre 0.7 y 3.5 de la cámara, en promedio 2.5 metros es una buena distancia. 

Otras cosas a tener en cuenta son: Profundidad monocular, Perspectiva curvilineal, escalas, oclusión, perspectiva arrea (difuminación por la atmosfera). Gradientes de texturas, e iluminación. Demanda acomodativa (los lentes se acomodan para enfocar un objeto en particular). Convergencia (los ojos rotan hacia adentro para cruza su linea de visión. 


