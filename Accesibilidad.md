# Practicas utilizadas
Dado el resultados de las herramientas utilizadas se hicieron uso de las siguientes practicas en base a cada una de las  sugerencias dadas y evaluadas:
1. Utilizar un content description para cada elemento utilizado en la aplicación, el resultado de esta practica puede ser visto en el video de talkback  donde todos los elementos cuantan con una descripcion adecuada.
2. Hacer uso de constrastes adecuados y tema correcto; Esta practica se puede evidenciar en el analisis realizado por Accessibility  Scanner
3. Implementar focus y objetos cliqueables ; La practia se implementa en base a las sugerencias dadas por Lint.
# Observaciones
Aunque se presento un [bug](https://github.com/MISO-4203-E07/vinilos-movil/issues/45) el cual se reporto mas adelante con respecto al contraste de los TextLayout y que la herramienta sigue detectando despues de la solucion, esta fue validad y aplicada con [https://contrast-ratio.com/]( https://contrast-ratio.com/)
# Análisis de accesibilidad

Para nuestro análisis de accesibilidad  se aplicaron los escaneos con las siguientes herramientas : 
* [Accessibility Scanner](https://github.com/MISO-4203-E07/vinilos-movil/wiki/Accesibilidad#accessibility-scanner---resultados)
* [TalkBack](https://github.com/MISO-4203-E07/vinilos-movil/wiki/Accesibilidad#lint----resultados)
* [Lint](https://github.com/MISO-4203-E07/vinilos-movil/wiki/Accesibilidad#lint----resultados) 





# Talkback - Resultados
Aun que se tuvo desde el principio la buena practica de usar la descripcion para cada uno de los accionables de la aplicacion, existieron algunos los cuales si se tuvieron que ajustar.

## Solución
Se ajustaron la mayoria de campos sin descripcion y se subieron los cambios en **feature/accessibility** para ver la navegacion por favor ver el video

[Video](https://youtu.be/4r__hIu91P8)

# Lint  - Resultados 
Aunque en el escaneo de Lint no nos arrojo resultados de accesbilidad 
<br>

![image](https://user-images.githubusercontent.com/31944043/144695986-844b87c9-e44d-40f8-9b92-6b3a069c8c9f.png)

Tomamos la desicion de usar la herramienta Design del IDE e iterar en cada uno de las view que teniamos  y de esta manera tener una mejor accesibilidad en un nivel mas detallado en cada view. Ejemplo de  las sugerencias dadas por la herramienta Design.

![image](https://user-images.githubusercontent.com/31944043/144696018-ed1f4e6c-d6d5-4095-b7b6-5e187c828f95.png)
<br>

Aunque seria extenso el informe ingresando en cada view y dejando evidencia de eso, si dejamos evidencia en el siguiente video de los hallazgos realizados : [Link](https://youtu.be/wkBPgtCD8m4) 
Como se puede evidenciar en el video, la mayor parte de los hallazgos tambien hacen alusion al mismo escaneo realizado por otras herramientas. Contraste, focus y labels.

## Solución
La solución aplicada  se realizo siguiento los auto fix que tiene el IDE, estos resultados se pueden evidenciar en la siguiente rama
**feature/accessibility**

## Observaciones
Aun que se apliquen las correciones, Accessibility Scanner no detectan dichas soluciones
Dejamos un bug abierto haciendo referencia al bug levantado por la comunidad en su repositorio

[https://github.com/MISO-4203-E07/vinilos-movil/issues/45](https://github.com/MISO-4203-E07/vinilos-movil/issues/45)

[https://github.com/material-components/material-components-android/issues/1040](https://github.com/material-components/material-components-android/issues/1040)



# Accessibility Scanner - Resultados
## Análisis
En base a los escaneos realizados por la aplicación concluimos que teníamos mayor mente fallas de accesibilidad a nivel visual.
La mayor cantidad de sugerencias fueron dadas a nivel de contrastes puesto que estamos manejando un tema oscuro por defecto en la aplicación y esto afecta la superposición de colores en esta paleta de colores.
## Solución
Para dicha solución se aplico por defecto el tema claro  (Light), a los títulos cambiaron a un color neutro (Negro) para que logre resaltar  y se incremento el foreground de los  campos de texto.
Dicha solución puede verse en la siguiente rama:

Y en el siguiente escaneo general de la aplicación:

## Imagenes - Previas
### Detalle artista
![image](https://user-images.githubusercontent.com/31944043/144695268-60145540-54e0-47c5-81c0-54c0ba759d27.png)
### Listado Artista
![image](https://user-images.githubusercontent.com/31944043/144695306-e3c52b9a-5784-4505-b3c9-b1179cd64a9f.png)
![image](https://user-images.githubusercontent.com/31944043/144695313-156568f9-8bb1-4942-adb4-4df6d089e5ef.png)
![image](https://user-images.githubusercontent.com/31944043/144695324-ccf47dc1-eca9-4d0c-9c24-1bb1fc910098.png)
### Listado Álbum
![image](https://user-images.githubusercontent.com/31944043/144695351-28ba1ced-8d23-40a8-8657-a2c2acccdf05.png)
![image](https://user-images.githubusercontent.com/31944043/144695361-8554c4ea-a2c4-49f2-9a92-5be61261eeaf.png)
![image](https://user-images.githubusercontent.com/31944043/144695373-73691c5a-cad9-4066-9b24-e1695d533346.png)
![image](https://user-images.githubusercontent.com/31944043/144695380-9f16c81e-c72f-403a-b2cd-2c91cd65e4d3.png)
![image](https://user-images.githubusercontent.com/31944043/144695388-02f808e2-efe2-4272-bcfc-8d98a4f4cd80.png)
### Detalle Álbum
![image](https://user-images.githubusercontent.com/31944043/144695405-5f059642-8e56-4d1a-83cc-b9bb98068ad8.png)
![image](https://user-images.githubusercontent.com/31944043/144695416-f54caf7b-843b-45a9-b662-c2bb1da7948c.png)
![image](https://user-images.githubusercontent.com/31944043/144695426-bc22fbad-d38e-4430-b5e8-9852bfb75b96.png)
![image](https://user-images.githubusercontent.com/31944043/144695434-759755df-16e5-469d-a607-071712c3a052.png
### Creación Álbum
![image](https://user-images.githubusercontent.com/31944043/144695461-752cafa5-a50b-4b8e-b358-09426437603a.png)
![image](https://user-images.githubusercontent.com/31944043/144695469-07ab19e6-9734-4294-9a95-60fd53e8d8e6.png)
![image](https://user-images.githubusercontent.com/31944043/144695478-7a6af280-4f3c-428a-9877-b7d31c204ad6.png)
### Asociar Canción
![image](https://user-images.githubusercontent.com/31944043/144695496-f45c10bf-20bb-4abd-8079-8f9fb79f4d7a.png)
![image](https://user-images.githubusercontent.com/31944043/144695507-e310a9ff-ca66-48cf-89e0-b1bdc01427cc.png)
![image](https://user-images.githubusercontent.com/31944043/144695525-2b387021-572d-4052-a517-b7e68957a4ee.png)
### Collecionistas
![image](https://user-images.githubusercontent.com/31944043/144697416-c17250b1-9873-4887-99a5-6942e0a0a143.png)
### Video - Resultado Solucion
[Video](https://youtu.be/h8O0iNy_9AM)


