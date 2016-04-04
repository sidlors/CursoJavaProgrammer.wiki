###Advanced Class Design

1. Identify when and how to apply abstract classes
1. Construct abstract Java classes and subclasses
1. Use the static and final keywords
1. Create top-level and nested classes
1. Use enumerated types


###Static & Final Keywords

In this post, we will see about static keyword in java.

So static keyword can be associated with:

1. Variable
1. Method
1. Block
1. Nested class

Lets go through each one by one.

Static variable:

If any instance variable is declared as static.It is known as static variable.

```java
static int countryCounter;  
```

Some points about static variables are:

* Static variable belongs to a class not to a object.
* Static variable are initialized only once in class area at the time of class loading
* All objects share single copy of static variable
* You don't need to create object to access static variable.You can directly access it using class name.
* Static variable can be accessed by instance java methods also.

If you create a class with two variables, one static, one non static.Non static variable of that class (objects created from that class) gets its own version of that variable. But with the static variable, it belongs to the class, and there is only one. Although any object from that class can reference it.

Example:

Lets take a very simple example.You want to track how many objects you have created.For that you have a static variable in your class.Lets say your class is Country.java

```java
package org.arpit.java2blog;  
/* 
 * @author:Arpit Mandliya 
 */  
public class Country {  
  
    //static variable  
   static int countryCounter;  
    
    // instance variable  
    String name;  
    int dummyCounter;  
    Country(String name)  
    {  
        this.name=name;  
        countryCounter++;  
          
        dummyCounter++;  
    }  
    
    public static void main(String[] args)  
    {  
        System.out.println("****************************************");  
  
        Country india=new Country("India");  
        System.out.println("Country Name: "+india.getName());  
        System.out.println("Number of country object created: "+Country.countryCounter);  
        System.out.println("Dummy counter not a static variable: "+india.dummyCounter);  
        System.out.println("****************************************");  
        Country france=new Country("France");  
        System.out.println("Country Name: "+france.getName());  
        System.out.println("Number of country object created: "+france.countryCounter);  
        System.out.println("Dummy counter not a static variable: "+france.dummyCounter);  
  
        System.out.println("****************************************");  
    }  
  
    public String getName() {  
        return name;  
    }  
  
    public void setName(String name) {  
        this.name = name;  
    }  
}  
```

Output:
When you run above program,you will get following results: 

```
****************************************  
Country Name: India  
Number of country object created: 1  
Dummy counter not a static variable 1  
****************************************  
Country Name: France  
Number of country object created: 2  
Dummy counter not a static variable 1  
****************************************  
```

En el ejemplo anterior, tenemos una variable estática denominada "countryCounter" así que cuando estamos creando un nuevo objeto, su valor se incrementa en 1 como variable de counterCounter está siendo compartida por todos los objetos de campo y tenemos variable de instancia denominada "dummyCounter" lo que cada vez se crea ningún nuevo objeto, su valor se inicializa a 0 de nuevo.

![](http://4.bp.blogspot.com/-tIYkHzQkx0g/UqQna05pqvI/AAAAAAAACXc/ajS5z3gX15M/s1600/static_3.jpg)

Static Method:

If any method is declared as static.It is known as static method.
```java
 public static void printCountryCounter()  
    {  
        System.out.println("Number of country object created: "+countryCounter);  
    }  
```

Some points about static methods are:
 Static method belongs to a class not to object.
 Static method can be invoked directly using a className.Although It can be invoked using objectName also
Generally static method are used for getting static fields.
You can access static methods through java instance methods.
You can not access non static method or instance variable in static methods.
A static method can not refer to this or super keyword.

Example:

We will create above example and will use one static method printCountryCounter for printing countryCounter variable.
Country.java

```java
package org.arpit.java2blog;  
/* 
 * @author:Arpit Mandliya 
 */  
public class Country {  
  
    String name;  
    static int countryCounter;  
    int dummyCounter;  
    Country(String name)  
    {  
        this.name=name;  
        countryCounter++;  
         
        dummyCounter++;  
    }  
      
  
    public static void main(String[] args)  
    {  
        Country india=new Country("India");  
         
        System.out.println("****************************************");  
        System.out.println("Country Name: "+india.getName());  
        printCountryCounter();  
        System.out.println("Dummy counter not a static variable: "+india.dummyCounter);  
        System.out.println("****************************************");  
        Country france=new Country("France");  
        System.out.println("Country Name: "+france.getName());  
        printCountryCounter();  
        System.out.println("Dummy counter not a static variable: "+france.dummyCounter);  
        System.out.println("****************************************");  
    }  
  
    public String getName() {  
        return name;  
    }  
  
    public void setName(String name) {  
        this.name = name;  
    }  
      
    public static void printCountryCounter()  
    {  
        System.out.println("Number of country object created: "+countryCounter);  
    }  
}  
```
Output:
When you run above program,you will get following results:  

```
****************************************  
Country Name: India  
Number of country object created: 1  
Dummy counter not a static variable 1  
****************************************  
Country Name: France  
Number of country object created: 2  
Dummy counter not a static variable 1  
****************************************  
```
