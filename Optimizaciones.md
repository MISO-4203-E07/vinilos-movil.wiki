Para este sprint se realizaron las mismas optimizaciones en el código para incorporar el manejo de estructuras de caché con HashMap, para almacenar la información de los coleccionistas al momento de ver el detalle de ellos. Estos cambios se presentan a continuación: 

* Caché Manager 

![cachemanager](https://user-images.githubusercontent.com/54548688/144784709-bbdcce05-c922-4994-ad84-36ba7fde7883.png)

Se observa la implementación de estructuras con el uso de HashMap, para el almacenamiento en memoria de los performers, albums y collectors. 

![hasmap-collector](https://user-images.githubusercontent.com/54548688/144784844-5e9dc749-8983-4484-86b7-8ac371692acd.PNG)

Se decide almacenar datos sólo cuando entra al detalle de cada uno, ya que esta información no cambia constantemente mientras que el listado total puede que se agreguen albumes, performers o collectors por otros usuarios. Lo cual es necesario mantener actualizada esta información, por tanto para los listados realiza peticiones a la red.

Así de esta manera, la primera vez si no encuentra registro en estas estructuras, realiza la petición respectiva a través del consumo del servicio, lo almacena en este hashMap para su uso posterior, con esto evita realizar de nuevo el request al servicio y se procesa más rápido la información. 

* No uso de SharedPreferences 

Como se evidencia en el código, se había implementado el uso de SharedPreferences para la información del collector pero se decide no utilizar este almacenamiento persistente en disco, por decisión del equipo, ya que este tipo de almacenamiento se utiliza frecuentemente para almacenar datos primitivos como números enteros, booleanos, strings. Por ejemplo para almacenar un booleano que le pueda indicar a la app si el usuario ya se encuentra logueado, un id del usuario o un token, entre otras. Por esta razón no es óptimo para almacenar objetos ya que sus estructuras pueden resultar complejas.

Además de esto, al principio se pudo serializar la clase Collector porque no tenia propiedades como album, pero como se agrego para determinar los albumes que tiene el coleccionista, es necesario serializar las demás clases que se van almacenar a través de la anotación @Serializable, pero existe un error con el tipo de dato Date, que no permite su serialización. Se buscó opciones para importar este tipo de datos de otra librería pero no se logró.

![Serializable-date](https://user-images.githubusercontent.com/54548688/144784169-e1d21b8d-3d9b-4ae1-b4f7-0a1c728c2f87.png)

Finalmente, se concluye que con las optimizaciones realizadas en esta sección, se tiene una aplicación más robusta, rápida al momento de acceder a los datos por el uso de caching y demás microoptimizaciones y buenas prácticas de consumo de memoria