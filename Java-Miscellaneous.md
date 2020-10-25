### Content
* [1. Java Imports](#java-imports)
* [2. Blocks](#blocks)
* [3. Access Modifier](#access-modifier)
* [4. Non-access modifiers](#non-access-modifiers)
* [5. Enum](#enum) 
* [6. Nested Class](#nested-class)
* [7. String](#string)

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

### Non-access modifiers
* static modifier
* final modifier

#### Static Modifier 
**Static Variable** : variable which are shared between multiple instance of the class (multiple objects).
```java
 public static int count = 0; 
```

**Static method** : static method are called using Class name , Even though it can also be called by instance.In static method, instance variables and methods cannot be called.
```java
Class A {
          public static getCount(){
             return count;
          }
}
```
```java
A.getCount();
```

#### Final Modifier
Final when used it is a non access modifier(it cannot be modified).A final class cannot be extended,  a final method cannot be overridden and final variable can be initialized at once.

Final class cannot be inheritated (Extends). In Java, wrapper classes are declared as Final. 
```java
// Final Class
final class FinalClass {

}
```
```java
// Final Method
final public void doSomething(){
}
```
```java
// Final variable  : Value can be assigned to variable only once. It is called immutable programming.
 final int i;
 i =5; 
```

```java
// final static variable
// value is static so it shared by all instance and final so value cannot be overridden.
// it has to be initialized while declaring or compile error
public static final int MONTHS = 12;
```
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

### Nested Class
Nested Class  : A class inside a class is called is nested.
Two types 
1. Inner Class
1. Static Nested class

```java
public class NestedClassRunner {

    int i = 5;
    static int j = 5;

    //Inner Class
    class InnerClass{
        public int method() {
            // static and instance variable of parent class can be accessed in inner class
            i++;
            return j++;
        }
    }

    // Static nested Class
    static class StaticNestedClass {
        public int method(){
            // i++; cannot access instance variable as this is a static class
            return j++;
        }
    }
}
```
```java
        // Initializing nested Static class
        NestedClassRunner.StaticNestedClass staticNestedClass = new NestedClassRunner.StaticNestedClass();
        System.out.println(staticNestedClass.method());

        // Initializing nested Inner class
        // it cannot be done directly first we need to initialize parent class and then using it we initialize inner class
        NestedClassRunner nestedClassRunner = new NestedClassRunner();
        NestedClassRunner.InnerClass innerClass = nestedClassRunner.new InnerClass();
        System.out.println(innerClass.method());
```

### String
Find
```java
       1. character at particular index use str.charAt(i);
       2. index of character then use str.indexOf('c');
       3. substring then, str.subString(12, 15) where 15 higher limit is excluded;
       4. starts with then , str.startsWith('T');
       5. ends with, then str.endsWith("again");
       6. contains some word , then str.contains("lot")- it returns true if its present
       7. is empty or not then use str.isEmpty()
       8. is equal(case sensitive) then, str.equals("value")- it returns ture or false
       9. is equal ignore case(which is not case sensitive) - str.equalsIgnoreCase("value")
```
Concatenate
```java
      1. str.concat("this is again") [ original str does not change only it uses new string with old concatenates with new ones]
      2. upper case, str.toUpperCase()
      3. lower case, str.toLowerCase()
      4. remove blank space in starting and ending sentence, str.trim()
      5. join() method ex: str.join(",","a","b","c") => "a,b,c" - string seperated by comma
      6. replace string : str.replace('a','z') => z        
     String is immutable you can use string Builder(not thread safe) or StringBuffer(thread safe)
```
