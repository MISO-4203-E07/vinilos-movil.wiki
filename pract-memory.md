## Buenas prácticas para consumo de memoria

* Uso de estructuras de datos optimizadas

Como se habló en la sección de optimizaciones se utilizó estructuras de caché con el uso de HashMap para hacer caching de información detallada de albumes, performers y collectors los cuales son los tipos de datos vistos a lo largo del curso, que hacen buen uso de memoria.

![Picasso](https://user-images.githubusercontent.com/54548688/144787944-a6036338-4d14-4d86-b4cd-80589ec212a9.png)

Además, para el manejo de imágenes durante el desarrollo de la aplicación se utilizó la librería Picasso, que al igual que Glide, son librerías para la gestión, carga y caching de imágenes en aplicaciones móviles. Ambas herramientas, proporcionan capacidades para caching en memoria y disco. Ambas herramientas facilitan, significativamente, la implementación de las tareas de caching y son ampliamente usadas por la comunidad.

Así mismo evitamos el uso de objetos innecesarios como, por ejemplo, los objetos que se declaran dentro de los ciclos. Como se utiliza retrofit para traer los datos del servicio, y con ayuda de Gson, el se encarga de mapear los datos a las respectivas clases, diferente a Volley donde debemos en ocasiones iterar sobre el cuerpo del mensaje que nos retorna el backend. 

![ciclos-for](https://user-images.githubusercontent.com/54548688/144788083-0ba8a754-6aa8-4169-b734-f17d25847a47.PNG)

El único ciclo que habíamos utilizado para obtener los albumes que tiene un coleccionista, al principio lo hicimos con un forEach pero se decide cambiar a ciclos indexados en vez de ciclos con iteradores o de tipo forEach que son menos costosos en procesamiento.