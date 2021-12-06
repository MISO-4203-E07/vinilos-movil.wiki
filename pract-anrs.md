## Buenas prácticas para evitar ANRs

* Uso de coroutines

Una buena práctica para evitar ANRs en nuestra aplicación es delegar la ejecución de tareas de peticiones de red en tareas asíncronas, con el uso de coroutines en kotlin, las cuales se implementaron desde el anterior Sprint, pero en este se continuo utilizando para la realización de las historias de usuario HU06, HU07 y HU08. Como se detalla a continuación: 

![collector-api](https://user-images.githubusercontent.com/54548688/144786313-a1a5bc1a-4f8a-4ce4-a660-391505de13fe.PNG)

Como se puede observar, se utilizan funciones de suspención (suspend fun) en la interfaz que definen los métodos GET que utiliza Retrofit para realizar las peticiones al servicio. 

![retrofit-broker](https://user-images.githubusercontent.com/54548688/144786545-d9ff7160-a7c6-4e29-90e9-c1ceade585ca.PNG)

Así mismo en el RetrofitBroker se utilizan suspend fun, debido a que para realizar un llamado a una función de suspención se debe hacer desde otra función de suspención.

![Collector-viewmodel](https://user-images.githubusercontent.com/54548688/144786890-03a018d7-0b87-46f1-b2c8-55d2afcaf71f.PNG)

Y finalmente, desde el CollectorViewModel se realiza el llamado a este método de obtener la información del coleccionista y sus albumes a través del ViewModelScope, utilizando el Dispatcher IO, el cual se usa para realizar peticiones de red, o procesos de lectura/escritura. De esta manera, evitamos que se ejecuten estas tareas en el hilo principal (MainThread), y evitamos que en algún momento se bloquee nuestra GUI y se genere un Application Not Responding (ANR)