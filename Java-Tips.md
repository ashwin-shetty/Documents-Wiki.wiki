### Java Imports
 1. **Default import** : String is in package java.lang. It is part of default import

2. Best practice is to import specific class then using .*

3. **Static import** (It is used when a static method is used multiple times in a class )

  a.    Import specific method
```java
	import static java.lang.System.out
	Then in method we can use 
	out.println("Static import");
```

   b.  Import all methods from specific class 	
```java
	//by doing so all static methods from class collection is imported
	import static java.util.Collections.*
	
	//in method 
	// instead of Collections.sort(new ArrayList<String>());
	sort(new ArrayList<String>());
```	

### Blocks

Any code between { } is called block.
Use block even when there is a single statement.

1. Blocks is used mainly in 3 ways 

a. **Static block** : It executes only once when static variable is accessed or first time when a object is intialized for that class
 static { }
```java
public class A {
    static {
        out.println("Static Block");
    }
}
```
 
b. **Initializer block** : It executes every time when a object is created for a class. It is used as common initialzer for all constructors. 

```java
import static java.lang.System.*;

public class A {

    {
        out.println("Common part of constructors");
    }

    public A() {
        out.println("Default Constructor invoked");
    }

    public A(int x) {
        out.println("Parametrized constructor invoked");
    }

} 
 ```
c. **Blocks inside a method** 
```java
   public void doSomething() {
       {
          int temp = somemethod1()
      } 
   
      {
       int temp  = sumMethod2() {
     }
   } 

```

### Access Modifier 
Type of access modifier
1. public
2. protected
3. default
4. private


 **Class Access modifier**  Class can have only public and default access modifier. 

a.) public access : When class with access public it can be acessed by any classes present in different packages by using import. One file can have only one public class and multiple default class 
	
package com.ashu.tips	
   public Class A {
   }	

b.) Default access modifier can be accessed only within the package

package com.ashu.tips	
    Class A {
   } 

**Method Access Modifier** 
1. Inside Same class : All access modifier works
2. Inside Same package : Other then private all access modifier works.
3. In different package : Only public method can be accessed 
4. In Inherited class : Protected works and other modifier based on package  

All variables  should be private other then variables which is declared as final.

### Enum
DayOfWeek is a built in enum which can be used as a reference for creating custom enums
#### Basic Enum 
```java
enum  Season {
    SUMMER,WINTER,FALL,SPRING;
 // 0,1,2,3 - Ordinal values 
}
```
```java
        Season season = Season.SPRING;
        System.out.println(season);
        //Result : SPRING
        season = Season.valueOf("SUMMER");
        System.out.println(season);
        //Result : SUMMER
        // Ordinal values are based on position of enum starting from 0
        System.out.println(Season.SUMMER.ordinal());
        // Result : 0
        System.out.println(Arrays.toString(Season.values()));
        // Result : [SUMMER, WINTER, FALL, SPRING]
```
#### Enum with values, constructor and Method  
```java
enum  Season {
    SUMMER(1),WINTER(2),FALL(3),SPRING(4);
 // 0,1,2,3 - Ordinal values
    private int value;
    
     Season(int value) {
        this.value = value;
    }
    
    public int getValue(){
        return value;
    }
}
```
```java
        Season season = Season.SPRING;
        System.out.println(season);
        //Result : SPRING
        season = Season.valueOf("FALL");
        System.out.println(season.getValue());
        //Result : 3
```