# Documento
[Estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/jd_alzate253_uniandes_edu_co/EcdE44S-YiFCpGQ50KOJZAYBmoPdvmQHKnO6Od6funYBvw?e=UvyKYA)
# Videos 

## Monkey Testing - Automaticas
### Comando
<code>
adb.exe shell monkey -p co.edu.uniandes.vinilos -v 10000 --pct-touch 70% --pct-nav 10% --pct-syskeys 5% --pct-trackball 5% --pct-motion 10%
</code>

### [Video](https://youtu.be/rdYqDR1-4Xw)

## Monkey Testing - Automaticas FireBase
### Configuracion
![Configuration](https://user-images.githubusercontent.com/31944043/143724107-ca5c9450-c760-447d-98b7-c0e95d51d91a.png)
### Resultado
![Resultado](https://user-images.githubusercontent.com/31944043/143724123-b07376c2-115b-4fbe-9a3c-91a1fb09c8f8.png)


# Videos 
## Pruebas Instrumentadas - Manuales TODO
###  [Video]()

## Pruebas No Instrumentadas - Espresso TODO
Evidencias TODO
![image](https://user-images.githubusercontent.com/31944043/142779341-6fc65e1a-55d1-481a-bc36-cb0389d28bfb.png)
###  [Video]()
###  [Video Con Dispositivos]()


### Nota de pruebas de borde
Debido a que en el curso, no hemos tenido la explicacion tecnica de como realizar pruebas de borde en Android, No fueron aplicadas. Sin embargo como equipo tuvimos la iniciativa de trabajar las pruebas de border para los cuales se utilizaron las siguientes herramintas:
* Hilt
* MockServer
* Mockito
* Injection
Pese a todas las alternativas que probamos no pudimos lograr el objetivo de las pruebas de borde solicitadas en la revision, pero tampoco en el materia se logra evidenciar como realizar dichas pruebas.
Dejamos evidencia en la rama [feature/Testing](https://github.com/MISO-4203-E07/vinilos-movil/tree/feature/Testing) para la revision de dichos approach

## Perfilamiento
Se ejecutó en el IDE Android Studio el perfilamiento de la APP Vinilos (Sprint 1) en los siguientes dispositivos con los siguientes resultados:
* Pixel

![Pixel_3_API_30_Profiler](https://user-images.githubusercontent.com/54548688/144361350-be8d9eeb-97ed-43d7-932f-0e866411d0c9.PNG)

_Profiler general_ -> Se evidencia el uso de procesamiento en CPU con algunos picos que no sobrepasan el 50%. También se observa el uso de memoria RAM la cual se mantiene en cierto rango sin variar significativamente. El uso de red para las peticiones al servicio y el consumo de energía que se mantiene en niveles bajos. 

![Pixel_3_API_30_Cpu](https://user-images.githubusercontent.com/54548688/144360891-957c6cbb-e36c-4a34-a9b8-7bfeaff29bca.PNG)
_CPU_ -> Como se puede observar para este dispositivo los picos de CPU más altos llegan cerca del 50% destinados a la app. Lo demás son procesos del sistema operativo, se puede evidenciar la cantidad de Threads: 39 

![Pixel_3_API_30_Ram](https://user-images.githubusercontent.com/54548688/144361598-35fbfc2a-5700-406d-b09e-ad62eea09610.PNG)
_Memoria RAM_ -> Como se mencionó anteriormente el uso de memoria RAM se mantiene en el rango de los 100Mb – 105Mb, donde se observa que en el cambio de actividad se incrementa un poco el uso de memoria. En la gráfica se observa la cantidad de ram que ocupa el código, el stack, Java, gráficos, entre otros. 

![Pixel_3_API_30_Network](https://user-images.githubusercontent.com/54548688/144361705-5ef2b0fe-fd05-45a6-bba5-d60fff367a96.PNG)
_Network_ -> En cuanto al uso de red, se observan picos en las interacciones del usuario con la aplicación, sobretodo en los cambios de actividad, debido a que en ese momento sólo se utilizaba un esquema “Network only”, por tanto para cargar los albumes, artistas y coleccionistas siempre hace el llamado al service. 

![Pixel_3_API_30_Energy](https://user-images.githubusercontent.com/54548688/144361940-a7011d05-e57a-46b8-97dc-aea34642d395.PNG)
_Energy_ -> Finalmente, para el consumo de energía se observa que no tiene picos altos de consumo y no sobrepasa los niveles ‘light’.

* Xiaomi Mi 10 (Api 30 )

![Xiaomi_Mi_10_Profiler](https://user-images.githubusercontent.com/54548688/144362255-b6412ad9-2e2b-424b-9be6-ddf52f103885.PNG)
_Profiler general_ -> El uso de procesamiento en CPU presenta algunos picos que no sobrepasan el 20%, esto se debe a que el dispositivo tiene mejores recursos que el anterior por tanto el uso de cpu es más óptimo. También se observa el uso de memoria RAM la cual se mantiene en cierto rango sin variar significativamente. El uso de red para las peticiones al servicio y el consumo de energía que se mantiene en niveles bajos con ciertos picos no significativos. 

![Xiaomi_Mi_10_Cpu](https://user-images.githubusercontent.com/54548688/144362334-a7aa4ca1-4275-4b50-82e4-eff37ae8c9c1.PNG)

_CPU_ -> Como se puede observar para este dispositivo los picos de CPU más altos llegan cerca del 20% destinados a la app. Lo demás son procesos del sistema operativo, se puede evidenciar la cantidad de Threads: 43 

![Xiaomi_Mi_10_Ram](https://user-images.githubusercontent.com/54548688/144362444-4f0d8f98-8367-4bdb-9e37-a9a2b13c2819.PNG)
_Memoria RAM_ -> El uso de memoria RAM se inicia con niveles de los 40Mb, llegando a su máximo de 206Mb, donde se observa que en el cambio de actividad se incrementa el uso de memoria. En la gráfica se observa la cantidad de ram que ocupa el código, el stack, Java, en este caso los gráficos nos ocupan gran parte de la ram, entre otros. Esto se debe a las características específicas del dispositivo. 

![Xiaomi_Mi_10_Network](https://user-images.githubusercontent.com/54548688/144362534-f606e970-6392-4652-bad0-0a081255462d.PNG)
_Network_ -> En cuanto al uso de red, se observan las peticiones al servicio al inicio de la app ya que en su actividad de inicio muestra los artistas, los cuales son consultados directamente en el api rest. Se generan picos en las interacciones del usuario con la aplicación, sobretodo en los cambios de actividad, debido a que en ese momento sólo se utilizaba un esquema “Network only”, por tanto para cargar los albumes, artistas y coleccionistas siempre hace el llamado al service. 

![Xiaomi_Mi_10_Energy](https://user-images.githubusercontent.com/54548688/144362665-d19376fe-ef39-4e19-b130-14f60f1b7706.PNG)
_Energy_ -> Finalmente, para el consumo de energía se observa que no tiene picos altos de consumo. Únicamente al inicio de la aplicación y no sobrepasa los niveles ‘light’. Como se dijo anteriormente, el consumo de energía también varía de dispositivo en dispositivo por las características específicas de cada uno. 

## Samsung A (Api 27)

![Samsung_A20_Profiler](https://user-images.githubusercontent.com/54548688/144363339-9f6d5ed0-5a70-424b-9bbc-99f70d646fc4.PNG)
_Profiler general_-> Se evidencia el uso de procesamiento en CPU con algunos picos que no sobrepasan el 40%. También se observa el uso de memoria RAM la cual se mantiene en cierto rango sin variar significativamente una vez se navega dentro de la aplicación. El uso de red para las peticiones al servicio se realizan debido a la interación del usuario y el consumo de energía que se mantiene en niveles bajos con algunos picos que llegan a un nivel medium. 

![Samsung_A20_Cpu](https://user-images.githubusercontent.com/54548688/144364037-a07b1ccb-0586-47a2-ab2c-3d944956dd2f.PNG)

_CPU_-> Como se puede observar para este dispositivo los picos de CPU más altos llegan cerca del 25% destinados a la app. Lo demás son procesos del sistema operativo, se puede evidenciar la cantidad de Threads: 47 

![Samsung_A20_Ram](https://user-images.githubusercontent.com/54548688/144364301-0e17c194-aa24-4754-8fd6-d7fbbcb61120.PNG)

_Memoria RAM_-> El uso de memoria RAM se inicia con niveles de los 40Mb, llegando a su máximo de 160Mb, donde se observa que en el cambio de actividad se incrementa el uso de memoria. En la gráfica se observa la cantidad de ram que ocupa el código, el stack, Java, gráficos, entre otros. Para este dispositivo se observa que el mayor consumo está en la parte Native y others. 

![Samsung_A20_Network](https://user-images.githubusercontent.com/54548688/144364369-b5973050-a7dc-45d9-b6eb-1d80fab45b84.PNG)

_Network_-> En cuanto al uso de red, se observan las peticiones al servicio al inicio de la app ya que en su actividad de inicio muestra los artistas, los cuales son consultados directamente en el api rest. Se generan picos en las interacciones del usuario con la aplicación, sobretodo en los cambios de actividad, debido a que en ese momento sólo se utilizaba un esquema “Network only”, por tanto para cargar los albumes, artistas y coleccionistas siempre hace el llamado al service. Conexiones: 1  

![Samsung_A20_Energy](https://user-images.githubusercontent.com/54548688/144364704-a3452004-faa8-43ca-9655-34013d185064.PNG)

_Energy_-> Finalmente, para el consumo de energía se observan algunos picos altos de consumo que llegan a niveles medium. Al inicio de la aplicación y en interacciones con el usuario se genera un consumo adicional de energía que sobrepasa los niveles ‘light’. Como se dijo anteriormente, el consumo de energía también varía de dispositivo en dispositivo por las características específicas de cada uno. 


## Micro Optimizaciones 
Para las microoptimizaciones se realizaron cambios en el código para incorporar el manejo de estructuras de caché como HashMap, también el uso de Shared Preferences y las recomendaciones de Lint en el análisis estático de código. Estas se presentan a continuación: 

* caché manager 

![cachemanager](https://user-images.githubusercontent.com/54548688/144366503-dad8eeb4-919d-4358-bc59-1f1efd0a4a73.PNG)

Se observa la implementación de estructuras con el uso de HashMap, para el almacenamiento en memoria de los performers y albums. 

![2](https://user-images.githubusercontent.com/54548688/144366851-25239c55-47a2-4359-a2fe-744fb9742095.PNG)

Así de esta manera, la primera vez si no encuentra registro en estas estructuras, realiza la petición respectiva a través del consumo del servicio, lo almacena en este hashMap para su uso posterior, con esto evita realizar de nuevo el request al servicio y se procesa más rápido la información. 

* SharedPreferences 

![3](https://user-images.githubusercontent.com/54548688/144367059-7d04f41a-f14b-4fcc-b555-9657ff58d1ed.PNG)

Se utiliza para almacenar la información de los coleccionistas en estructuras llave/valor. 

![4](https://user-images.githubusercontent.com/54548688/144367187-66fa2162-4130-4c37-b131-5e6b843796b0.PNG)

Con esto, de manera similar a las estructuras de caché, al principio, si no encuentra información almacenada en los SharedPreferences, realiza la respectiva petición al servicio, una vez retorne el resultado, lo almacena en las preferencias para su consulta posterior. La diferencia con las estructuras de caché utilizadas anteriormente, es que estás persisten en la app, es decir, almacenan estos datos en disco. 

* Análisis estático con Lint 

Se presentan los resultados de la inspección de código realizada al proyecto Vinilos, antes de realizar las microoptimizaciones. Los resultados se presentan a continuación: 

![5](https://user-images.githubusercontent.com/54548688/144367462-910a0df2-744b-4783-be88-c3eb0290f49e.PNG)
Se puede evidenciar 32 warnings para la parte de Performance, agrupadas en 2 grupos de la siguiente forma: 

* Invalidating All RecyclerView Data

![6](https://user-images.githubusercontent.com/54548688/144367650-fc7a3d10-9755-437e-aceb-a4e5e98831b5.PNG)
Donde nos indica que el NotifyDataSetChange() no es la forma más eficiente de notificar cambios de eventos en los items del adaptador. 

* Unused resources 

![Colors](https://user-images.githubusercontent.com/54548688/144367781-237d1d00-4c9a-403e-9853-6f3e8e0cd044.PNG)
En el archivo colores.xml existen referencias de colores que no son utilizadas. 

![Dimens](https://user-images.githubusercontent.com/54548688/144367868-c094d2df-ca45-49c2-94d3-a3e9ffb2b54c.PNG)
En el archivo dimens.xml existen referencias de dimensiones que no son utilizadas. 

![Ic_launcher](https://user-images.githubusercontent.com/54548688/144367974-fb2376e9-6b08-4df9-95c5-be25adc5da38.PNG)

También se tienen archivos de imágenes que no son utilizadas por la aplicación. 

![Strings](https://user-images.githubusercontent.com/54548688/144368047-8e238c1e-0396-48fd-8b7c-7d2d3c7d0a26.PNG)

En el archivo strings.xml existen referencias de textos que no son utilizadas. 

![Themes](https://user-images.githubusercontent.com/54548688/144368115-a0580d76-ba32-48df-9114-cc10dc9e2b2d.PNG)
En el archivo themes.xml existen referencias de temas que no son utilizadas. 

Con los resultados anteriores se realiza un refactor de estos hallazgos, con el fin de realizar estas mejoras, eliminando recursos no usados. Al final se realiza de nuevo el análisis con Lint, obteniendo estos resultados: 

![FinalResult](https://user-images.githubusercontent.com/54548688/144368285-c4aa2a6c-eea5-4fcb-9d28-a447cce35e07.PNG)

Como se puede observar, ya no se tienen hallazgos en la parte de Performance de la aplicación. Es decir, ya no se tienen errores ni warnings. 

## Perfilamiento de la app después de aplicar microoptimizaciones y manejo de caché y SharedPrefences 

* Dispositivo Xiaomi Mi 10 

![Xiaomi_Mi_10_Profiler](https://user-images.githubusercontent.com/54548688/144368765-98837d4f-080e-4b2c-81fa-c2f996cde57b.PNG)
_Profiler general_ -> En cuanto a uso de CPU se observa que no sobrepasa el 20% en los picos de procesamiento, de resto se mantiene por debajo del 10%. En el uso de memoria RAM se observan ciertas variaciones debido a que como se implementan estructuras de caché realiza más operaciones de escritura y lectura en memoria. El uso de red para las peticiones al servicio se realizan tan solo la primera vez en ciertos escenarios debido a la interación del usuario con la aplicación, una vez se tengan datos del detalle de albumes y coleccionistas, por ejemplo, no se vuelve a realizar el request. Finalmente, en cuanto a energía genera picos de consumo (nivel medium) al momento del arranque de la aplicación, y una vez se inicia la primera actividad se mantiene en niveles bajos ‘light’. 

![Xiaomi_Mi_10_Cpu](https://user-images.githubusercontent.com/54548688/144368892-dac24fe1-f048-4e9c-89c3-4006a0abdda4.PNG)
_CPU_ -> Como se puede observar para este dispositivo los picos de CPU más altos llegan cerca del 15% destinados a la app. Lo demás son procesos del sistema operativo, se puede evidenciar la cantidad de Threads: 44. Lo cual comparados al release anterior de la app, disminuye el procesamiento de CPU 

![Xiaomi_Mi_10_Ram](https://user-images.githubusercontent.com/54548688/144368993-1ced58b9-8289-48cc-b7c6-dc50e31b42b6.PNG)
_Memoria RAM_ -> La memoria inicia con niveles cerca de los 60Mb, llegando a su máximo de 190Mb, donde se observa que ha aumentado su uso por el hecho de utilizar caché para persistir los datos localmente mientras la app está en uso. 

![Xiaomi_Mi_10_Network](https://user-images.githubusercontent.com/54548688/144369106-ca6c6952-0c09-41b1-8707-aadbdbaceec8.PNG)
_Network_ -> Se observan que las peticiones al servicio son menos frecuentes al momento de interactuar con la app ya que al inicio de la app muestra los artistas, los cuales son consultados directamente en el api rest. Se generan picos de conexiones con el servicio cuando el usuario navega en la aplicación, para consultar la información la primera vez tanto para cargar los albumes, artistas y coleccionistas. Después de la primera conexión, almacena algunos datos en caché y SharedPreferences por lo que se nota más fluidez en la app. SIn embargo, realiza request para la carga del listado de albumes y colecciones, para el detalle si los almacena en caché. Conexiones: 1 

![Xiaomi_Mi_10_Energy](https://user-images.githubusercontent.com/54548688/144369185-a2aba669-56aa-4449-b900-289d5faa532b.PNG)
Energy -> Finalmente, para el consumo de energía se observan algunos picos de consumo que llegan a niveles medium pero solamente al inicio de la aplicación. De resto en la navegación e interacciones con el usuario se genera un consumo bajo con niveles ‘light’.  
