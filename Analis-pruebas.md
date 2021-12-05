# Monkey Testing - ADB
## Eventos
El numero de eventos a trabajar es de **10000** esto para tener un mayor margen de ejecución sobre la aplicación.
La ejecución se realizara sobre  API 30  - Device Pixel

|   Evento	| Porcentaje  	|   Motivo 	|  
|---	        |---	        |---	        |
|   TOUCH	|  70 %         |   Se realiza el uso de touch debido a que es el evento que mas usabilidad le da a la prueba permitiendo lograr encontrar mas fallas ya que generara una mayor cantidad de eventos de posible falla 	|   	
|   NAV	        |  20 %         |   Puesto que la aplicación no posee una alta navegabilidad , se deja el evento con un  margen bajo de ejecución pero de igual manera se deja lo suficiente para poder movilizarse a lo largo de la aplicación	|   
|   SYSKEYS	|  2 % 	        |   Ya que la aplicación no tiene muchos eventos sobre estas acciones se deja un margen bajo mas sin embargo se deja cierto margen de acción sobre estos eventos	|   	|   	
|   MOTION      |  3 %      	|   Ya que no se posee tantas acciones con esta funcionalidad se deja un margen bajo, ya que solo será usado en 3 componentes nada mas	        |   	
|   TRACKBALL   |  5 %       	|  Se deja un evento aleatorio para aumentar el margen de acción a la detección de fallos 	|   	|   	
## Code

<code>
adb.exe shell monkey -p co.edu.uniandes.vinilos -v 10000 --pct-touch 70% --pct-nav 20% --pct-syskeys 2% --pct-trackball 5% --pct-motion 3%
</code>

## [Video](https://youtu.be/oKiYbYM_T7U)

## Explicación resultados

Como se evidencia en el video, podemos ver que los eventos de **TOUCH** son aquellos que mas nos permiten navegabilidad sobre la aplicación apoyándose de igual manera de los **SYSKEYS** y de esta manera recorrer la aplicación. Sin embargo algunos eventos tales como  **MOTION** y **NAV**no ayudan mucho puesto que acceden a funcionalidades tales como notificaciones y hace que algunos eventos tales como **TOUCH**  se desperdicien.

El resultado de los Monkey indica que no se genera errores o exception checked las cuales detengan la ejecución de la aplicación.

![image](https://user-images.githubusercontent.com/31944043/144532602-639fba0e-1469-4772-97ef-ab0cd3193d3d.png)

_Se recomendaría ejecutar mas iteraciones con la misma configuración pero sobre diferentes componentes abiertos antes de su ejecución_

# Monkey Testing - Automaticas FireBase
## Configuracion
![Configuration](https://user-images.githubusercontent.com/31944043/143724107-ca5c9450-c760-447d-98b7-c0e95d51d91a.png)
## Resultado
![Resultado](https://user-images.githubusercontent.com/31944043/143724123-b07376c2-115b-4fbe-9a3c-91a1fb09c8f8.png)
## Resultado Detallado
![image](https://user-images.githubusercontent.com/31944043/144534569-1bb5b845-eac3-4029-85c3-c0a065077df6.png)
## Analisis
Aun que Firebase tiene grandes capacidades, por conocimientos tecnicos dados en el CodeLab solo manejamos las pruebas de la capa gratutita la cual aplica acciones como monkey dentro del scope de la aplicacion, hubiese sido mas interesante poder ver mas opciones de FireBase


