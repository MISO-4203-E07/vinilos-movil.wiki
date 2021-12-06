Para las optimizaciones se realizaron cambios en el código para incorporar el manejo de estructuras de caché como HashMap, también el uso de Shared Preferences para persistir información y obtener datos directamente de disco aún después de cerrar la aplicación. Estas se presentan a continuación: 

* Caché Manager 

![cachemanager](https://user-images.githubusercontent.com/54548688/144366503-dad8eeb4-919d-4358-bc59-1f1efd0a4a73.PNG)

Se observa la implementación de estructuras con el uso de HashMap, para el almacenamiento en memoria de los performers y albums. 

![2](https://user-images.githubusercontent.com/54548688/144366851-25239c55-47a2-4359-a2fe-744fb9742095.PNG)

Así de esta manera, la primera vez si no encuentra registro en estas estructuras, realiza la petición respectiva a través del consumo del servicio, lo almacena en este hashMap para su uso posterior, con esto evita realizar de nuevo el request al servicio y se procesa más rápido la información. 

* SharedPreferences 

![3](https://user-images.githubusercontent.com/54548688/144367059-7d04f41a-f14b-4fcc-b555-9657ff58d1ed.PNG)

Se utiliza para almacenar la información de los coleccionistas en estructuras llave/valor. 

![4](https://user-images.githubusercontent.com/54548688/144367187-66fa2162-4130-4c37-b131-5e6b843796b0.PNG)

Con esto, de manera similar a las estructuras de caché, al principio, si no encuentra información almacenada en los SharedPreferences, realiza la respectiva petición al servicio, una vez retorne el resultado, lo almacena en las preferencias para su consulta posterior. La diferencia con las estructuras de caché utilizadas anteriormente, es que estás persisten en la app, es decir, almacenan estos datos en disco. 
