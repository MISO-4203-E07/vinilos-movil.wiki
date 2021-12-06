En este sprint también se ejecutó el perfilamiento de nuestra APP Vinilos (Sprint 3) y se comparó los resultados con los anteriores resultados. Esto se hizo en los siguientes dispositivos con los siguientes resultados:

* Pixel 2 (API 28)

[Video recording profiler](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%203/Profiler_Pixel_2_API_28.mp4?csf=1&web=1&e=1BuX8G)

![Pixel_2_API_28_Profiler](https://user-images.githubusercontent.com/54548688/144786412-c29848e5-1d0a-4f8f-ba59-45b5a5935aa7.PNG)

Se evidencia un significativo procesamiento en CPU y consumo de memoria en el inicio de la aplicación con algunos picos que no sobrepasan el 50% para CPU y 220Mb para RAM. El uso de red para las peticiones al servicio y el consumo de energía que se mantiene en niveles bajos. 

![Pixel_2_API_28_Cpu](https://user-images.githubusercontent.com/54548688/144783908-1d52afa6-3086-4390-b4b3-94fe3fe7ed18.png)
_CPU_ -> Como se puede observar para este dispositivo los picos de CPU más altos llegan cerca del 50% destinados a la app. Lo demás son procesos del sistema operativo, se puede evidenciar la cantidad de Threads: 32 

![Pixel_2_API_28_Ram](https://user-images.githubusercontent.com/54548688/144783963-715c7ef0-ac59-4088-9d56-cfd838255d07.png)
_Memoria RAM_ -> El uso de memoria RAM se mantiene en 96Mb, donde se observa que en el inicio de la actividad se consumo mucho espacio.

![Pixel_2_API_28_Network](https://user-images.githubusercontent.com/54548688/144784029-1e638ac4-3c96-4dea-b9cd-f26453a2d76d.png)
_Network_ -> En cuanto al uso de red, se observan picos en las interacciones del usuario con la aplicación, sobretodo en los cambios de actividad, debido a que en ese momento sólo se utilizaba un esquema “Network only”, por tanto para cargar los albumes, artistas y coleccionistas siempre hace el llamado al service. 

![Pixel_2_API_28_Energy](https://user-images.githubusercontent.com/54548688/144784083-8d7657a4-2de7-4fb6-92fa-d6ddaecf6f0b.png)
_Energy_ -> Finalmente, para el consumo de energía se observa que no tiene picos altos de consumo y no sobrepasa los niveles ‘light’.

* Xiaomi Mi 10 (Api 30 )

[Video recording profiler](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%203/Profiler_Xiaomi_Mi_10.mp4?csf=1&web=1&e=EyQg6k)

[ScreenRecord navegacion app dispositivo](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%203/Screenrecorder_Xiaomi_Mi_10.mp4?csf=1&web=1&e=WbzdNP)

![Xiaomi_Mi_10_Profiler](https://user-images.githubusercontent.com/54548688/144784761-af9650ca-ad83-4cdd-a12b-19cedaaf2d30.PNG)
_Profiler general_ -> El uso de procesamiento en CPU presenta algunos picos que no sobrepasan el 20%, esto se debe a que el dispositivo tiene mejores recursos que el anterior por tanto el uso de cpu es más óptimo. También se observa el uso de memoria RAM la cual se mantiene en cierto rango sin variar significativamente. El uso de red para las peticiones al servicio y el consumo de energía que se mantiene en niveles bajos con ciertos picos no significativos. 

![Xiaomi_Mi_10_Cpu](https://user-images.githubusercontent.com/54548688/144784807-7a9d6c55-f7f9-40ab-9b84-6f5b73df189d.png)

_CPU_ -> Como se puede observar para este dispositivo los picos de CPU más altos llegan cerca del 20% destinados a la app. Lo demás son procesos del sistema operativo, se puede evidenciar la cantidad de Threads: 43 

![Xiaomi_Mi_10_Ram](https://user-images.githubusercontent.com/54548688/144784867-4a84ce82-8009-4667-bb48-6103762c8745.png)
_Memoria RAM_ -> El uso de memoria RAM se inicia con niveles de los 40Mb, llegando a su máximo de 206Mb, donde se observa que en el cambio de actividad se incrementa el uso de memoria. En la gráfica se observa la cantidad de ram que ocupa el código, el stack, Java, en este caso los gráficos nos ocupan gran parte de la ram, entre otros. Esto se debe a las características específicas del dispositivo. 

![Xiaomi_Mi_10_Network](https://user-images.githubusercontent.com/54548688/144784902-6c6d1063-38d2-4ba3-9bb9-b74ed5255966.png)
_Network_ -> En cuanto al uso de red, se observan las peticiones al servicio al inicio de la app ya que en su actividad de inicio muestra los artistas, los cuales son consultados directamente en el api rest. Se generan picos en las interacciones del usuario con la aplicación, sobretodo en los cambios de actividad, debido a que en ese momento sólo se utilizaba un esquema “Network only”, por tanto para cargar los albumes, artistas y coleccionistas siempre hace el llamado al service. 

![Xiaomi_Mi_10_Energy](https://user-images.githubusercontent.com/54548688/144784940-9ef70672-c4cc-450b-8bb6-a92e07710184.png)
_Energy_ -> Finalmente, para el consumo de energía se observa que no tiene picos altos de consumo. Únicamente al inicio de la aplicación y no sobrepasa los niveles ‘light’. Como se dijo anteriormente, el consumo de energía también varía de dispositivo en dispositivo por las características específicas de cada uno. 

## Samsung A20 (Api 27)

[Video recording profiler](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%203/Profiler_Samsung_A20.mp4?csf=1&web=1&e=Ycsqbu)

[ScreenRecord navegacion app dispositivo](https://uniandes-my.sharepoint.com/:v:/r/personal/jd_alzate253_uniandes_edu_co/Documents/MISO/8%20Movil/Sprints/Entregables%20Sprints/Sprint%203/ScreenRecoder_Samsung_A20.mp4?csf=1&web=1&e=7f1l7S)

![Samsung_A20_Profiler](https://user-images.githubusercontent.com/54548688/144784973-87ddd6c4-15a2-4346-958b-bac7d0b40596.PNG)
_Profiler general_-> Se evidencia el uso de procesamiento en CPU con algunos picos que no sobrepasan el 40%. También se observa el uso de memoria RAM la cual se mantiene en cierto rango sin variar significativamente una vez se navega dentro de la aplicación. El uso de red para las peticiones al servicio se realizan debido a la interación del usuario y el consumo de energía que se mantiene en niveles bajos con algunos picos que llegan a un nivel medium. 

![Samsung_A20_Cpu](https://user-images.githubusercontent.com/54548688/144785042-18aaf2e1-6a23-4d6c-952e-6a4960a6ef5c.png)

_CPU_-> Como se puede observar para este dispositivo los picos de CPU más altos llegan cerca del 25% destinados a la app. Lo demás son procesos del sistema operativo, se puede evidenciar la cantidad de Threads: 47 

![Samsung_A20_Ram](https://user-images.githubusercontent.com/54548688/144785079-104b32a0-eb09-475d-a3cf-6d8adf507410.png)

_Memoria RAM_-> El uso de memoria RAM se inicia con niveles de los 40Mb, llegando a su máximo de 160Mb, donde se observa que en el cambio de actividad se incrementa el uso de memoria. En la gráfica se observa la cantidad de ram que ocupa el código, el stack, Java, gráficos, entre otros. Para este dispositivo se observa que el mayor consumo está en la parte Native y others. 

![Samsung_A20_Network](https://user-images.githubusercontent.com/54548688/144785119-2f007f80-8f37-41b5-b72e-90330248fb88.png)

_Network_-> En cuanto al uso de red, se observan las peticiones al servicio al inicio de la app ya que en su actividad de inicio muestra los artistas, los cuales son consultados directamente en el api rest. Se generan picos en las interacciones del usuario con la aplicación, sobretodo en los cambios de actividad, debido a que en ese momento sólo se utilizaba un esquema “Network only”, por tanto para cargar los albumes, artistas y coleccionistas siempre hace el llamado al service. Conexiones: 1  

![Samsung_A20_Energy](https://user-images.githubusercontent.com/54548688/144785190-7b816441-eeaa-4d71-95c1-21c84a3835f9.png)

_Energy_-> Finalmente, para el consumo de energía se observan algunos picos altos de consumo que llegan a niveles medium. Al inicio de la aplicación y en interacciones con el usuario se genera un consumo adicional de energía que sobrepasa los niveles ‘light’. Como se dijo anteriormente, el consumo de energía también varía de dispositivo en dispositivo por las características específicas de cada uno. 

* Conclusiones

- Se logra evidenciar que el dispositivo Pixel 2 (API 28) es quien más procesamiento de cpu y consumo de energía tiene con respecto a los otros dispositivos.
- Se observa que al inicio de la aplicación todos los dispositivos reportaron un leve incremento en el consumo de memoria RAM, esto puede deberse al uso de estructura de caché que se disponen para almacenar información de los albumes, performers y collectors.
- En todos los dispositivos se disminuyen los llamados de red, debido a la implementación de caching, para almacenar información y consultarla más rápido.
- En cuanto al consumo de energía podemos evidenciar que el único dispositivo que superó los niveles light, fué el primero y esto creemos que se debe a la versión de Android y a las bajas capacidades de recursos que tenía puesto que era un dispositivo emulado, el cual no superaba 1 Gb de RAM y 800 Mb de almacenamiento en disco.