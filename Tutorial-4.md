Para la siguiente semana empecé a revisar el contenido de la librería *OVR*, o _Oculus Utilities for Unity_. Estas librerías utilizan por debajo el SDK (el cual ya intente explorar, pero no hubo mucho avance). Permite el manejo de los diferentes diferentes inputs que provee Oculus, ya sean los sensores del HMD o los diferentes controles con los que se puede utilizar el oculus (XboxOne, teclado, touch y pointer, entre otros). 

Por otro lado, seguí con la modificación del uso de la cámara, para que se mueve en la dirección en la que cose encuentra mirando, lo cual efectivamente marea, y mucho. Para ponerlo a prueba, importe varios assets de piedras y terreno rocoso, para empezar a construir una pista, así mismo importe un asset de un vehiculo (una especia de Jeep) con el cual estoy intentando que la cámara se encuentra fija en un punto del jeep, mientras que sean las ruedas las que se muevan con el control, y las ruedas indicaran el movimiento del jeep.

![](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/rocoso.PNG?raw=true)

![](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/carrito.PNG?raw=true)

Utilizando la librería de OVR, se ha mejorado un poco el movimiento de la cámara, pues se  tiene una para cada ojo, y se acomodan correctamente para los lentes. De igual forma se percibe mejor los objetos que se tienen al frente. Se espera a lo largo de esta semana, poder dar una GUI que indique la velocidad del vehículo, y que además tenga una ruta bien definida con obstáculos para recorrer esquivando. Sigo buscando como no marear con el movimiento.