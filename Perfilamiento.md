Se ejecutó en el IDE Android Studio el perfilamiento de la APP Vinilos (Sprint 1) en los siguientes dispositivos con los siguientes resultados:
* Pixel 3 (API 30)

[Video recording profiler](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%202/Pixel_3_API_30_Profiler_Video.mp4?csf=1&web=1&e=sJsdTl)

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

[Video recording profiler]( https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%202/Xiaomi_Mi_10_Profiler_Video.mp4?csf=1&web=1&e=0qpOQr )

[ScreenRecord navegacion app dispositivo](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%202/Xiaomi_Mi_10_Screenrecorder.mp4?csf=1&web=1&e=4P5aWD)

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

## Samsung A20 (Api 27)

[Video recording profiler](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%202/Samsung_A20_Profiler_Video.mp4?csf=1&web=1&e=u27RMh)

[ScreenRecord navegacion app dispositivo](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%202/Samsung_A20_Screenrecord.mp4?csf=1&web=1&e=E87CZN)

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

## Perfilamiento de la app después de aplicar microoptimizaciones y manejo de caché y SharedPrefences 

* Dispositivo Xiaomi Mi 10

[Video recording profiler](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%202/Xiaomi_Mi_10_Profiler_Video.mp4?csf=1&web=1&e=s9moR1)

[ScreenRecord navegacion app dispositivo](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%202/Xiaomi_Mi_10_Screenrecorder.mp4?csf=1&web=1&e=lIoGfi)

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


* Cuadro comparativo 

| - | - | - | - | - |
| - | CPU | RAM | NETWORK | ENERGY | 
| Pixel A3 (API 30) | - | - | - | - |
| Xiamoi Mi 10 (API 30) | - | - | - | - |
| Samsung A20 (API 27) | - | - | - | - | 