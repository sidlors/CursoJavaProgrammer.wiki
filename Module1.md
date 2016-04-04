##Modulo1

###Modificadores de Acceso

Los modificadores de acceso nos introducen al concepto de encapsulamiento. El encapsulamiento busca de alguna forma controlar el acceso a los datos que conforman un objeto o instancia, de este modo podríamos decir que una clase y por ende sus objetos que hacen uso de modificadores de acceso (especialmente privados) son objetos encapsulados.

Es muy posible que nuestras aplicaciones vayan a ser usadas por otros programadores o usuarios con cierto nivel de experiencia; haciendo uso de los modificadores de acceso podremos asegurarnos de que un valor no será modificado incorrectamente por parte de otro programador o usuario. Generalmente el acceso a los atributos se consigue por medio de los métodos get y set, pues es estrictamente necesario que los atributos de una clase sean privados.

:notebook: *Toma Nota*
> Siempre se recomienda que los atributos de una clase sean privados y por tanto cada atributo debe tener sus propios métodos get y set para obtener y establecer respectivamente el valor del atributo.

:notebook: *Toma Nota*
> Siempre que se use una clase de otro paquete, se debe importar usando import. Cuando dos clases se encuentran en el mismo paquete no es necesario hacer el import pero esto no significa que se pueda acceder a sus componentes directamente.

Veamos un poco en detalle cada uno de los modificadores de acceso

###Modificador de acceso private

El modificador private en Java es el más restrictivo de todos, básicamente cualquier elemento de una clase que sea privado puede ser accedido únicamente por la misma clase por nada más. Es decir, si por ejemplo, un atributo es privado solo puede ser accedido por lo métodos o constructores de la misma clase. Ninguna otra clase sin importar la relación que tengan podrá tener acceso a ellos.

	
```java
package aap.ejemplo1;
public class Ejemplo1
{
	private int atributo1;//Este atributo es privado
	private int contador = 0; //Contador de registro

	//Si un atributo es privado podemos crear método get y set ...
	//... para éste y permitir el acceso a él desde otras instancias

	public void setAtributo1(int valor)
	{
		contador++;//Contador que lleva el registro de ediciones del atributo1
		atributo1 = valor;//Establecemos el valor del atributo
	}

	public int getAtributo1()
	{
		return atributo1;//Retornamos el valor actual del atributo
	}
	
	//Get para el contador
	public int getContador()
	{
		return contador;
	}
	//Notar que no ponemos un set, pues no nos interesa que el contador pueda ser cambiado.
}
```	

En el ejemplo anterior vemos lo que mencioné al comiendo, tenemos un atributo privado y permitimos el acceso a él únicamente por medio de los métodos de get y set, notemos que estos métodos son públicos y por tanto cualquiera puede accederlos. Lo realmente interesante con los métodos get y set es que nos permiten realizar cualquier operación como por ejemplo llevar una cuenta de la veces que se estableció el valor para el atributo permitiéndonos mantener nuestro sistema sin problemas. También debemos notar que debido a que los métodos get y set son propios de la clase no tienen problemas con acceder al atributo directamente.

El modificador por defecto (default)
Java nos da la opción de no usar un modificador de acceso y al no hacerlo, el elemento tendrá un acceso conocido como defaulto acceso por defecto que permite que tanto la propia clase como las clases del mismo paquete accedan a dichos componentes (de aquí la importancia de declararle siempre un paquete a nuestras clases).

	
```java
package aap.ejemplo2;
public class Ejemplo2
{
	private static int atributo1;//Este atributo es privado
	static int contador = 0; //Contador con acceso por defecto

	public static void setAtributo1(int valor)
	{
		contador++;//Contador que lleva el registro de ediciones del atributo1
		atributo1 = valor;//Establecemos el valor del atributo
	}

	public static int getAtributo1()
	{
		return atributo1;//Retornamos el valor actual del atributo
	}
}
```	

###Ejemplo 2	

```java
package aap.ejemplo2;

public class Ejemplo2_1
{
    public static int getContador()
    {
            return Ejemplo2.contador;//Accedemos directamente al contador desde otra clase
    }
}
```

###Modificador de acceso protected

El modificador de acceso protected nos permite acceso a los componentes con dicho modificador desde la misma clase, clases del mismo paquete y clases que hereden de ella (incluso en diferentes paquetes). Veamos:

	
```java
package aap.ejemplo3;

public class Ejemplo3
{
    protected static int atributo1;//Atributo protected
    private static int atributo2; //Atributo privado
    int atributo3;//Atributo por default
    
    public static int getAtributo2()
    {
        return atributo2;
    }
}
```	

	
```java
package aap.ejemplo3_1;

import aap.ejemplo3.Ejemplo3;//Es necesario importar la clase del ejemplo 3

public class Ejemplo3_1 extends Ejemplo3
{
    public static void main(String[] args)
    {        
        //La siguientes dos líneas generan error, pues atributo2 es privado y atributo 3 es default
        //System.out.println(atributo2);
        //System.out.println(atributo3);
        
        System.out.println(atributo1);//Sí tenemos acceso a atributo1
    }
}
```

###Modificador public

El modificador de acceso public es el más permisivo de todos, básicamente public es lo contrario a private en todos los aspectos (lógicamente), esto quiere decir que si un componente de una clase es public, tendremos acceso a él desde cualquier clase o instancia sin importar el paquete o procedencia de ésta.

	
```java
package aap.ejemplo4;

public class Ejemplo4
{
    public static int atributo1; //Atributo publico
    
    public static void metodo1()
    {
        System.out.println("Método publico");
    }
}
```
	

	
```java
package paquete.externo;

import aap.ejemplo4.Ejemplo4; //importamos la clase del ejemplo4

public class ClaseExterna
{
    public static void main(String[] args)
    {
        System.out.println(Ejemplo4.atributo1);
        //Tuvimos Acceso directo por ser publico

        Ejemplo4.metodo1(); //Metodo1 también es publico
    }
}
```


A continuación y ya para finalizar, pondré una pequeña tabla que resume el funcionamiento de los modificadores de acceso en Java.	


|Scope/Lugar|Misma clase|Mismo Paquete|Subclase|Otro paquete|
|---|---|---|---|---|
|private| Si  |No   |No   |No |No|
|default| Si  |Si   |No   |No |Si|
|protected|Si |Si   |Si/No|No |Si|
|public   |Si |Si   |Si   |Si |Si|

###Sobre Escritura de Métodos

Cada vez que se tiene una clase que hereda un método de una superclase, se tiene la oportunidad de sobreescribir el método (a menos que dicho método esté marcado como final). El beneficio clave al sobreescribir un método heredado es la habilidad de definir un comportamiento específico para los objetos de la subclase.Veamos un ejemplo de la sobreescritura de un método heredado:

```java
public class Animal {

public void comer(){
System.out.println("Animal comiendo...");
}
}

```

```java
class Caballo extends Animal{
public void comer(){
System.out.println("Caballo comiendo...");
}
}
```
Al momento de que Caballo hereda de la clase Animal obtiene el método comer() definido en Animal, sin embargo, se desea especificar un poco más el comportamiento de Caballo al momento de llamar a comer(), por lo tanto se define un método con el mismo nombre dentro de la clase Caballo. Debido a que ambos métodos tienen el mismo nombre, para saber qué método se invocará en tiempo de ejecución es necesario saber a qué objeto se está refiriendo. P. ej.:

```java
public static void main(String... args){
Animal a = new Animal();
Caballo c = new Caballo();
a.comer();
c.comer();
}
```

Al ejecutar el código anterior obtenemos lo siguiente:

> Animal comiendo...
> Caballo comiendo...

Ahora en su versión polimórfica:

```java
public static void main(String... args){
Animal a = new Caballo();
Caballo c = new Caballo();
a.comer();
c.comer();
}
```

Obtenemos lo siguiente:

> Caballo comiendo...
> Caballo comiendo...

En la primera ejecución del método tenemos una referencia a un Animal pero el objeto es un Caballo, por lo tanto, el método invocado es la versión definida en la clase Caballo. Es importante mencionar que al momento de invocar un método sobre una referencia Animal en un objeto Caballo solamente se podrá ejecutar el métodos si la clase Animal lo define, p. ej.:

```java
class Animal {

public void comer(){
System.out.println("Animal comiendo...");
}
}
```

```java
class Caballo extends Animal{
public void comer(){
System.out.println("Caballo comiendo...");
}
public void relinchar(){
System.out.println("Caballo relinchando...");
}
}
```

```java
class ProbarMetodos{

public static void main(String... args){
Animal a = new Caballo();
Caballo c = new Caballo();
a.comer();
c.comer();
a.relinchar(); //error!
}
}
```

Aún cuando la clase Caballo define un método llamado relinchar(), la clase Animal no sabe que dicho método existe, por lo tanto, el compilador arrojará un error cuando se intente invocar al método relinchar() desde una referencia Animal, no importa que el objeto Caballo sí lo tenga.

###Reglas para sobreescribir un método


Las reglas básicas para la sobreescritura de métodos son las siguientes:

* + La lista de argumentos del método debe ser exactamente la misma.
* + El tipo de retorno debe de ser el mismo o un subtipo del tipo de retorno declarado originalmente.
* + El nivel de acceso no debe de ser más restrictivo.
* + El nivel de acceso puede ser menos restrictivo.
* + Los métodos de instancia pueden ser sobreescritos solamente si han sido heredados por la subclase.
* + Los métodos sobreescritos pueden arrojar cualquier excepción no verificada(de tiempo de ejecución) por el compilador.
* + Los métodos sobreescritos NO pueden arrojar excepciones verificadas por el compilador.
* + No se puede sobreescibir un método marcado como final.
* + No se puede sobreescibir un método marcado como estático (static).
* + Si un método no puede ser heredado, no puede ser sobreescrito.

Invocar la versión de la superclase de un método sobreescrito::

En algunas ocasiones necesitamos invocar al método escrito en la superclase en lugar de la versión que hemos sobreescrito, para ello se utiliza la palabra super seguida de un punto(.) y posteriormente el nombre del método a invocar, p. ej.:

```java
class Caballo extends Animal{
public void comer(){
super.comer();
}
}
```


##Sobrecarga de Métodos

> Si dos o más métodos tienen el mismo nombre, pero diferente argumento entonces se llama sobrecarga de métodos. 

¿Por qué hariamos eso (el mismo nombre pero el argumento diferente)? 

Vamos a tomar un ejemplo. Que desea imprimir sueldo del empleado y en ocasiones compañía da bonificación a sus empleados otras veces no lo hace.

Por lo que si la empresa no dan bono entonces podemos utilizar el método *printSalary(int salario)* y si se da el bono entonces podemos utilizar *printSalary(int salario, bonos int)* por lo que ambos métodos están haciendo misma operacion pero sus entradas son diferentes por lo que aumentará la legibilidad de programas; de no ser asi  se convertirá en código difícil de entender.

```java
public class Employee{  
      
    public void printSalary(int salary)  
    {  
        System.out.println("Salary without bonus : "+salary);  
          
    }  
      
    public void printSalary(int salary,double bonus)  
    {  
        System.out.println("Salary with bonus : "+(salary+bonus));  
          
    }  
    public static void main(String args[])  
    {  
          
        Employee e1=new Employee();  
        // if no bonus provided, we can use this method  
        e1.printSalary(20000);  
        System.out.println("**********************");  
        // If bonus provided we can pass to overloaded method and add to salary  
        e1.printSalary(20000, 10000);  
    }  
}  
```

###Reglas de la sobrecarga de métodos

**Número de argumentos:** método sobrecargado puede tener un número diferente de argumentos 

**Tipo de Datos Diferentes:** métodos con diferentes tipos de datos de argumento

**Tipo de retorno:** se puede cambiar el retorno del método

**Cambiado Orden de argumentos:** Si cambia la secuencia de argumentos entonces también es válida la sobrecarga método siempre que disponga de argumentos diferentes tipos de datos.

:notebook: 
Por lo que puede sobrecargar método que utiliza tres maneras:

1. Al cambiar el número de argumentos
```java

public class Employee{  
      
    public void printSalary(int salary)  
    {  
        System.out.println("Salary without bonus : "+salary);  
          
    }  
      
    public void printSalary(int salary,double bonus)  
    {  
        System.out.println("Salary with bonus : "+(salary+bonus));  
          
    }  
  
  public void printSalary(double salary)    {  
        System.out.println("Salary without bonus : "+salary);  
          
    }  
  
    public static void main(String args[])  
  
    {  
          
         Employee e1=new Employee();  
        // if no bonus provided, we can use this method  
        //will call printSalary(int)  
        e1.printSalary(20000);  
        Employee e2=new Employee();  
        // will call printSalary(double)  
        e2.printSalary(30000.5);  
        System.out.println("**********************");  
        // If bonus provided we can pass to overloaded method and add to salary  
        e1.printSalary(20000, 10000);  
    }  
}  
```

1. Al cambiar el tipo de datos de los argumentos
```java
package org.arpit.java2blog;  
  
public class Employee{  
      
    public void printSalary(int salary)  
    {  
        System.out.println("Salary without bonus : "+salary);  
          
    }  
      
    public void printSalary(int salary,double bonus)  
    {  
        System.out.println("Salary with bonus : "+(salary+bonus));  
          
    }   
 public void printSalary(double bonus,int salary)  
    {  
        System.out.println("Salary with bonus : "+(salary+bonus));  
          
    }  
  
  
    public static void main(String args[])  
    {  
          
        Employee e1=new Employee();  
        // if no bonus provided, we can use this method  
        e1.printSalary(20000);  
        System.out.println("**********************");  
        // If bonus provided we can pass to overloaded method and add to salary  
        e1.printSalary(20000, 10000);<  
      // Changing sequence   
        e1.printSalary(2000.5, 20000);   
    }   
}  

```
1. Al cambiar secuencia de argumentos si son de diferentes tipos



###SobreCarga de Constructores

Una clase puede definir varios constructores para permitir inicializar un objeto con más o menos atributos.
Podríamos tener un constructor sin argumentos para crear un objeto con unos atributos por defecto y varios constructores con argumentos dependiendo de a qué atributos queramos dar valor.

```java
public class Tecnico{
 public static final double SALARIO_BASE = 600;
 private String nombre;
 private int departamento;
 private float sueldo;
 
public Tecnico(){   //Constructor sin parámetros.
 nombre = "";
 departamento = 0;
 sueldo = SALARIO_BASE;
 }
 
public Tecnico(String nombre, int departamento, float sueldo){   //Constructor con todos los parámetros.
 this.nombre = nombre;
 this.departamento = departamento;
 this.sueldo = sueldo;
 }
 
public Tecnico(String nombre, float sueldo){   //Constructor con tres parámetros, que utiliza this().
 this(nombre, 0, sueldo);
 }
 
}
```

El primer constructor sin parámetros inicializa todos los atributos con valores por defecto para nombre, departamento y sueldo.

El segundo constructor tiene parámetros para cada atributo de Tecnico.
El tercer constructor tiene dos parámetros, nombre y sueldo. La referencia this se utiliza como forma de envío de llamada a otro constructor (siempre dentro de la misma clase), en este caso el segundo constructor.

Es decir en esta llamada:

Tecnico t3 = new Tecnico (“Jose Luis”, 1300.50f);
Estaremos invocando al constructor con tres parámetros así:  Tecnico(“Jose Luis”, 0, 1300.50f)

Los constructores no se heredan

Aunque las subclases heredan todos los métodos y variables de sus superclases, no heredan sus constructores.

Las clases sólo pueden obtener un constructor de dos formas: debe escribirlo el programador o, si éste no lo escribe, debe usar el constructor predeterminado. Siempre se llama al constructor del nivel superior además de llamar al constructor subordinado.

Llamada a constructores de nivel superior

Puede llamar a un determinado constructor de una superclase como parte de la inicialización de una subclase utilizando la palabra clave super en la primera línea del constructor de la subclase. Es preciso suministrar los argumentos adecuados a super().

Cuando no hay ninguna llamada a super con argumentos, se llama implícitamente al constructor de la superclase que tenga cero argumentos. Si en la superclase no hubiera un constructor sin argumentos se produciría un error de compilación.

La llamada super() puede adoptar cualquier cantidad de argumentos adecuados para los distintos constructores disponibles en la superclase, pero debe ser la primera sentencia del constructor.

:notebook: *Toma Nota*

* Si se utilizan, es preciso que super o this sean la primera línea del constructor.
* Si un constructor no contiene ninguna llamada a super(…) ni a this(…), el compilador introduce una llamada al constructor de la superclase sin argumentos.
* Otros constructores pueden llamar también a super(…) o this(…), con lo que iríamos encadenando llamadas a constructores. Al final el constructor de la clase de nivel superior se ejecutará antes que ningún otro constructor subordinado.
* Un constructor nunca puede tener ambas llamadas super(…) y this(…).


##Conversiones de tipos

###Operador instanceof

Como hemos visto, es posible utilizar objetos mediante referencias a sus superclases. Por lo tanto, a veces es necesario saber con qué objetos reales estamos tratando. Para ello tenemos el operador instanceof.

Por ejemplo, si tenemos la siguiente jerarquía de clases, utilizaríamos el operador instanceof para realizar unas acciones u otras dependiendo del objeto que realmente tengamos:

```java
public class Contrato{...}
```

```java
public class Deposito extends Contrato{...}
```

```java
  public class Prestamo extends Contrato{...}
```

```java
public void finalizarContrato(Contrato c){
    if (c instanceof Deposito){
        //Devolver intereses
        //Poner indicador de contrato vivo a falso
    }
    else if (c instanceof Prestamo){
        //Poner importePendiente a 0
        //Poner indicador de contrato vivo a falso
    }
}
```
¿Como podemos realizar estas acciones si para nuestro compilador c es de tipo Contrato y no podríamos acceder a métodos de Deposito y de Prestamo? Haciendo una conversión de tipos.

Conversión de tipos

En los casos como el anterior, en el que ya hemos comprobado mediante el operador instanceof que el objeto es una subclase concreta, es posible acceder a toda la funcionalidad del objeto convirtiendo la referencia.

Para el ejemplo anterior sería:

```java
public void finalizarContrato(Contrato c){
    if (c instanceof Deposito){
        Deposito d = (Deposito) c;
        //Devolver intereses
        d.devolverIntereses();
        //Poner indicador de contrato vivo a falso
        d.setIndContratoVivo(false);
    }
    else if (c instanceof Prestamo){
        Prestamo p = (Prestamo)c;
        //Poner importePendiente a 0
        p.setImportePendiente(0);
        //Poner indicador de contrato vivo a falso
        p.setIndContratoVivo(false);
    }
}
```

Si no realizamos la conversión, cualquier llamada a un método provocará error al no localizar tal método en la superclase.

Debemos tener en cuenta:

Las conversiones en dirección ascendente (de un objeto de una subclase a una referencia a una superclase o interfaz) siempre están permitidas, y de hecho, no precisan el operador de conversión. Se pueden hacer mediante una simple asignación.

```java
Prestamo pr = new Prestamo();
Contrato c = pr;  //"Padre" = "Hijo" siempre posible y no necesario cast.
```

Si Prestamo implementa Firmable con el método firmar, también es legal la asignación directa:

```java
Prestamo pr = new Prestamo();
Firmable f = prestamo;
f.firmar(); //podremos llamar a los métodos de la interfaz,
//ya que están implementados en Prestamo.
```

Y más aún, si tenemos la clase PrestamoHipotecario que hereda de Prestamo, que implementa a Firmable, también podemos hacer la asignación directa. Ya que PrestamoHipotecario hereda también la función Firmar por Prestamo implementar a Firmable.

```java
PrestamoHipotecario hip = new PrestamoHipotecario();
Firmable f = hip;
f.firmar();
```

En las conversiones de dirección descendente (de un objeto de una superclase a una referencia a una subclase), el compilador debe poder considerar que la conversión es posible, para esto, la clase destino de la conversión tiene que ser una subclase del tipo de referencia actual.

```java
Contrato c = new Contrato();
Prestamo p = (Prestamo) c; // "Hijo" = "Padre" necesita cast.
//El compilador no dará fallo pues parece posible la conversión.
//Prestamo es una subclase de Contrato.
...

Empleado e = new Empleado();
Prestamo p = (Prestamo) e; //En este caso el compilador considera
//que es imposible la conversión. Ni siquiera está en la jerarquía.
//Provocará un error 'Inconvertible types'
```
Si el compilador permite la conversión, todavía no podemos cantar victoria, el tipo de objeto se comprueba durante el tiempo de ejecución. Si el objeto que se va a convertir no es realmente del tipo al que se hace la conversión, se producirá un error en tiempo de ejecución. Será una excepción ClassCastException.

```java
Contrato c1 = new Contrato();
Contrato c2 = new Prestamo();
 
Prestamo p1 = (Prestamo) c1; //Compila pero genera ClassCastException al ejecutar.
Prestamo p2 = (Prestamo) c2; //Compila y se ejecuta correctamente.
```