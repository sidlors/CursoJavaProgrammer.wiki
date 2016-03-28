Lo primero sera crear nuestro proyecto a partir de un arquetipo simple que MAVEN ya nos proporciona

> $ mvn archetype:generate

Con este comando nos mostrara las plantillas de proyectos que existen en el repositorio central de maven (Aprox 1600) de la cual nosotros escogeremos **maven-archetype-quickstart**

> $ mvn archetype:generate -DgroupId=mx.com.practica -DartifactId=Proyecto1 -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

![](http://snag.gy/PfLhW.jpg)

Lo siguente sera cambiarnos a la carpeta recien creada por maven para generar la importacion a eclipse

> $ cd Practica1

> $ mvn eclipse:eclipse

Abrimos eclipse

![](http://snag.gy/zUyOS.jpg)

File -> import

![](http://snag.gy/wnGzZ.jpg)

Seleccionamos nuestra ruta donde corrimos los comandos anteriores

![](http://snag.gy/1NLsY.jpg)

Nuestro proyecto ya esta importado

![](http://snag.gy/OpreP.jpg)



