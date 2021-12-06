Para este sprint se realizaron las mismas optimizaciones en el código para incorporar el manejo de estructuras de caché con HashMap, para almacenar la información de los coleccionistas al momento de ver el detalle de ellos. Estos cambios se presentan a continuación: 

* Caché Manager 

![cachemanager](https://user-images.githubusercontent.com/54548688/144784709-bbdcce05-c922-4994-ad84-36ba7fde7883.png)

Se observa la implementación de estructuras con el uso de HashMap, para el almacenamiento en memoria de los performers, albums y collectors. 

![hasmap-collector](https://user-images.githubusercontent.com/54548688/144366851-25239c55-47a2-4359-a2fe-744fb9742095.PNG)

Se decide almacenar datos sólo cuando entra al detalle de cada uno, ya que esta información no cambia constantemente mientras que el listado total puede que se agreguen albumes, performers o collectors por otros usuarios. Lo cual es necesario mantener actualizada esta información, por tanto para los listados realiza peticiones a la red.

Así de esta manera, la primera vez si no encuentra registro en estas estructuras, realiza la petición respectiva a través del consumo del servicio, lo almacena en este hashMap para su uso posterior, con esto evita realizar de nuevo el request al servicio y se procesa más rápido la información. 

* SharedPreferences 

![No-use-sharedPreferences]()

Así mismo se decide no utilizar el almacenamiento persistente en disco con los SharedPreferences, por decisión del equipo, ya que este tipo de almacenamiento se utiliza frecuentemente para almacenar datos primitivos como números enteros, booleanos, strings. Por ejemplo para almacenar un booleano que le pueda indicar a la app si el usuario ya se encuentra logueado, un id del usuario o un token, entre otras. Por esta razón no es óptimo para almacenar objetos ya que sus estructuras pueden resultar complejas.

Además de esto es necesario serializar las clases que se van almacenar a través de la anotación @Serializable, pero existe un error con el tipo de dato Date, que no permite su serialización. Se buscó opciones para importar este tipo de datos de otra librería pero no se logró.


![Serializable-date](https://user-images.githubusercontent.com/54548688/144784169-e1d21b8d-3d9b-4ae1-b4f7-0a1c728c2f87.png)