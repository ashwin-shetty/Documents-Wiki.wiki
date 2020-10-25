# Java Exception Handling
#### Exceptions
Exceptions can be caused by bad code or due to environment or configuration issue. 
Two keys of exception handling 
   1. Friendly message to end user
   2. Enough information to Debug the problem

```java
 public void basicExceptionMethod() {
        try {
            String str = null;
            str.length();
            System.out.println("End Method");
        } catch (Exception ex) {
            ex.printStackTrace();
        }

    } 
```

```java	
 1. In exception there is a Hierarchy ex: NullPointerException extends RuntimeException , RuntimeException extends Exception, Exception is the superclass
 2. Can have multiple catch block 
 3. Can have multiple strategy for catch block
 4. if the exception is not handled in the method then it has to handled in the calling method, otherwise subsequent method would not be executed.
 5. if any other exception occurs which is not handled then exception would occur. 
 6. catch block hierarchy should always be from subclass to super class Exception.
 7. in java 7- you can add multiple exception in the same block
	
       ex: catch(IOException | SQLException ex)
		{
		ex.printStackTrace();
		}
	
```	
 Consider below example, 

```java
// Example 1
// Try block throws null pointer exception
// use more specific NullPointerException instead of  Exception(since NullPointerException is the subclass of Exception)
	private static void method1() {
        try {
            String str = null;
            str.length();
            
        }
        catch (NullPointerException ex)
        {
            System.out.println("null pointer expception");
        }
        
       
    }
```
```java
// Example 2
// Here  we are calling the 4th element of array "i" which does not exist so it throws "ArrayIndexOutOfBoundsException" 
// use ArrayIndexOutOfBoundsException exception instead of Exception class
	private static void method1() {
        try {
           
            int[] i = {1,2,3};
            int num = i[3];
        }
        
        catch(ArrayIndexOutOfBoundsException ex){
            System.out.println("ArrayIndexoutofBoundException");
        }
       
    }
```

#### Exception handling best practice.

1. Never hide exceptions.
2. Do not use it for flow control
3. Think about the user.
4. Think about the support team.
5. Think about the calling method.
6. Have global exception handling.