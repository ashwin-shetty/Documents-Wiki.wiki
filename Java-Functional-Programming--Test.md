Imperative Approach is traditional way of coding . Declarative approach or Functional Programming is using streams and other advanced option.


java.util.function is a package that contains functional interfaces used in lambda expression and method references

### Predicate

```java
// Predicate is where Object is sent as input and return type is Boolean
static Predicate<String> isPhoneNumberPredicate = number -> number.length() == 11;
static Predicate<String> containsNumber3 = number -> number.contains("3");

// use one predicate
Boolean result4 = isPhoneNumberPredicate.test("9192345432");

// use two or more predicate
Boolean result3 = isPhoneNumberPredicate.and(containsNumber3).test("9192345432");

```

### Bi Predicate
### Function
```java
// Function is one input and one output  Function<T,R>  T is input and R is output
Function<Integer, Integer> incrementByOneFunction = number -> number++;
//usage
int result = incrementByOneFunction.apply(1);

// Chaining Function
    static Function<Integer, Integer> incrementByOneFunction = number -> number+1;
    static Function<Integer, Integer>  multiplyByTenFunction = number -> number*10;
    static Function<Integer, Integer>  addbyOneAndMultiplyByTen = incrementByOneFunction.andThen(multiplyByTenFunction);
// usage
 int result = addbyOneAndMultiplyByTen.apply(10);
```

### Bi Function 
```java
// Function with two input and one output  Function<T,V,R>  T & V   is input and R is output
BiFunction<Integer, Integer, Integer> incrementAndMultiply = (num1, num2) -> ((num1 + 1) * num2);        
//usage
 int result2 = incrementAndMultiply.apply(25,5);        

  