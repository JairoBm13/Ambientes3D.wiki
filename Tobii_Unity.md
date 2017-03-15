Para esta segunda semana de la tecnología 2, planee en seguir un ejemplo/tutorial ofrecido por _Tobii_. El tutorial se puede encontrar [acá](http://developer.tobii.com/getting-started-tobii-eyex-sdk-for-unity/). Este tutorial introduce que se necesita para que _unity_ soporte el uso del _EyeTracking_, así cómo lo básico para poder hacer un proyecto que puede utilizar estas propiedades. 

Lo primero es descargar el SDK para _unity_, se puede encontrar en el tutorial antes referenciado. 

![TobiiUnitySDK](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/tobiiUnitySdk.PNG?raw=true)

Una vez descargado, ya se puede importar en algún proyecto de _unity_ como _assets_.

![ImportingSDK](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/importTobii.PNG?raw=true)

Y ya con eso se puede crear GameObjects, de cualquier tipo, con solo colocarle el componente _Gaze Aware_. De esta manera, utilizando `using Tobii.EyeTracking;` en algún script, ya se puede acceder a ese componente. Lo siguiente es código de ejemplo de lo que estoy haciendo por ahora.

![gazeComponent](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/GazeAware.PNG?raw=true)

```C#

using UnityEngine;
using Tobii.EyeTracking;

[RequireComponent(typeof(GazeAware))]
public class bouncing : MonoBehaviour {

    private GazeAware _gazeAware;
    private Rigidbody flyingObject;
    private int direction = 1;

    void FixedUpdate(){
	if (_gazeAware.HasGazeFocus){
		flyingObject.AddForce (Vector3.right * direction * 50);
	}
    }
}
```
Y para esta semana empecé un proyecto que consiste en una pista con obstáculos móviles, los cuales no puedes tocar, y se mueven a gran velocidad. Mientras estas mirándolos se mueven y rebotan en las paredes, y solo estan quieto cuando no se estan mirando. La gracia es que sea un juego donde tienes que decidir en que momento detener los objetos, y con los ojos cerrados tengas que cruzar.

![zewardo](https://github.com/JairoBm13/Ambientes3D/blob/master/Imagenes/juegoTobii.PNG?raw=true)

