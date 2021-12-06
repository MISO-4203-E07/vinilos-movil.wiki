## Micro-optimizaciones

* Análisis estático con Lint 

Se presentan los resultados de la inspección de código realizada al proyecto Vinilos, antes de realizar las microoptimizaciones. Los resultados se presentan a continuación: 

![5](https://user-images.githubusercontent.com/54548688/144786879-ff6f8492-3ff7-4f7a-acf4-f891d3ae95c1.PNG)
Se puede evidenciar 32 warnings para la parte de Performance, agrupadas en 2 grupos de la siguiente forma: 

* Invalidating All RecyclerView Data

![6](https://user-images.githubusercontent.com/54548688/144786941-dd70ecd8-5d82-4eb0-8820-e75bc78a998d.PNG)
Donde nos indica que el NotifyDataSetChange() no es la forma más eficiente de notificar cambios de eventos en los items del adaptador. 

* Unused resources 

En el archivo colores.xml existen referencias de colores que no son utilizadas. 

En el archivo dimens.xml existen referencias de dimensiones que no son utilizadas. 

También se tienen archivos de imágenes que no son utilizadas por la aplicación. 


En el archivo strings.xml existen referencias de textos que no son utilizadas. 

En el archivo themes.xml existen referencias de temas que no son utilizadas. 

Con los resultados anteriores se realiza un refactor de estos hallazgos, con el fin de realizar estas mejoras, eliminando recursos no usados. Al final se realiza de nuevo el análisis con Lint, obteniendo estos resultados: 


Como se puede observar, ya no se tienen hallazgos en la parte de Performance de la aplicación. Es decir, ya no se tienen errores ni warnings. 
