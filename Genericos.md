Las características de Java Generics se han añadido al lenguaje Java desde Java 5. Los genéricos suman una forma de especificar los tipos de hormigón a clases de propósito general y los métodos que operaban en el objeto antes. Suena un poco abstracto, por lo que vamos a ver algunos ejemplos usando colecciones de forma inmediata.

Nota: Los genéricos de Java se pueden utilizar con otras clases que el clasess colección, pero es más fácil de mostrar los fundamentos de genéricos de Java utilizando colecciones.

La interfaz de lista representa una lista de instancias de objetos. Esto significa que podríamos poner cualquier objeto en una lista. Aquí hay un ejemplo:

```java
  List list = new ArrayList();
  list.add(new Integer(2));
  list.add("a String");
```

Debido a que cualquier objeto puede ser añadido, también se tendría que lanzar objetos obtenidos a partir de estos objetos. Por ejemplo:

```java
Integer integer = (Integer) list.get(0);
String string   = (String) list.get(1);
```

Muy a menudo sólo utiliza un único tipo con una colección. Por ejemplo, sólo se mantiene tipos mixtos de algo más en el conjunto de cadenas o, y no como lo hice en el ejemplo anterior.

Con Java Generics se puede establecer el tipo de la colección para limitar qué tipo de objetos se puede insertar en la colección. Además, usted no tiene que emitir los valores que se obtiene de la colección. Aquí hay un ejemplo usando características de Java de genéricos:

```java
List<String> strings = new ArrayList<String>();

strings.add("a String");
String aString = strings.get(0);
```

###Loop para  genéricos de Java 

Desde Java 5 también se tiene un nuevo ciclo for (también conocida como "for each") que funciona bien con colecciones generified. Aquí hay un ejemplo:

```java
List<String> strings = new ArrayList<String>();

//... add String instances to the strings list...

for(String aString : strings){
  System.out.println(aString);
}
```

Esto bucle *for each* itera a través de todas las instancias de String guardados en la lista de cadenas. Para cada iteración, la siguiente instancia serie se asigna a la variable laCadena. Este ciclo for es más corto que el original bucle while donde iteraría las colecciones iterador y llame Iterator.next () para obtener la siguiente instancia.

###Listas Genericos en Java
La interfaz Lista de Java (java.util.List) se puede generalizar, es decir los onjetos de la lista se puede de un tipo, de modo que sólo los objetos de ese tipo se pueden insertar y leer de esa lista. Aquí hay un ejemplo:

```java
List<String> list = new ArrayList<String>;
```



###Sets Genericos en Java
###Mapas Genericos en Java


