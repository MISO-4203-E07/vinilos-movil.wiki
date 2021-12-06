## Micro-optimizaciones

* Análisis estático con Lint 

Como en el sprint 2 se ejecuta el analizador estático de Android, Lint, el cual arroja los siguientes resultados en su inspección de código: 

![Lint-sprint3](https://user-images.githubusercontent.com/54548688/144786879-ff6f8492-3ff7-4f7a-acf4-f891d3ae95c1.PNG)

Se puede evidenciar 2 warnings para la parte de Performance, agrupadas en 1 solo grupo: 

* Unused resources 

Donde nos indica que en los archivos colores.xml y strings existen referencias de colores y textos que no son utilizadas. Se procede a eliminar estos registros.

También se observa 1 warning para la categoría Accesibility la cual se corrije también, eliminando la propiedad focusable en el xml del layout activity_create_album.

Con los resultados anteriores se realiza un refactor de estos hallazgos, con el fin de realizar estas mejoras, eliminando recursos no usados. Al final se realiza de nuevo el análisis con Lint, obteniendo estos resultados: 

![unused-resources](https://user-images.githubusercontent.com/54548688/144786941-dd70ecd8-5d82-4eb0-8820-e75bc78a998d.PNG)

Como se puede observar, ya no se tienen hallazgos en la parte de Performance de la aplicación. Es decir, ya no se tienen errores ni warnings. 

Es de aclarar, que durante el desarrollo de la aplicación se tomaron en cuenta detalles de buenas prácticas de programación desde un principio. Esto resultó importante debido a que también se realizó una inspección detallada de nuestro código para buscar microoptimizaciones pero se encontró que no teniamos referencias fuertes a variables u objetos dentro de ciclos, ni llamados innecesarios dentro de los ciclos de vida de los componentes.
