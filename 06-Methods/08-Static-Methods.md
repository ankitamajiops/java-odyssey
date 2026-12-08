# Static Methods in Java

## 1. Introduction

In Java, a static method is a method that belongs to the class rather than an individual object.

It can be called using the class name without creating an object of that class.

The `static` keyword is used to declare a static method.

## 2. Syntax

```java
static returnType methodName(parameters) {
    // Statements
}
```

Example:

```java
static void display() {
    System.out.println("Hello Java!");
}
```

## 3. Example of a Static Method

```java
public class Main {

    static void greet() {
        System.out.println("Welcome to Java!");
    }

    public static void main(String[] args) {
        Main.greet();
    }
}
```

**Output:**

```text
Welcome to Java!
```

**Explanation:**

1. `static` declares the method as static.
2. `greet()` is the method name.
3. `Main.greet()` calls the method using the class name.
4. No object is required to call this method.

## 4. Calling a Static Method

There are two common ways to call a static method.

### A. Using the Class Name

```java
public class Main {

    static void display() {
        System.out.println("Static method called");
    }

    public static void main(String[] args) {
        Main.display();
    }
}
```

**Output:**

```text
Static method called
```

This is the recommended way when calling a static method from outside its class.

### B. Calling Directly Within the Same Class

A static method can also be called directly from another method in the same class.

```java
public class Main {

    static void display() {
        System.out.println("Hello!");
    }

    public static void main(String[] args) {
        display();
    }
}
```

**Output:**

```text
Hello!
```

## 5. Static Methods with Parameters

Static methods can accept parameters just like ordinary methods.

```java
public class Main {

    static void add(int a, int b) {
        int sum = a + b;
        System.out.println("Sum = " + sum);
    }

    public static void main(String[] args) {
        Main.add(10, 20);
    }
}
```

**Output:**

```text
Sum = 30
```

## 6. Static Methods with Return Values

A static method can also return a value.

```java
public class Main {

    static int square(int number) {
        return number * number;
    }

    public static void main(String[] args) {
        int result = Main.square(5);

        System.out.println("Square = " + result);
    }
}
```

**Output:**

```text
Square = 25
```

## 7. Important Rules of Static Methods

1. Static methods belong to the class.
2. They can be called using the class name without creating an object.
3. They can directly access static members of the same class.
4. They cannot directly access non-static instance variables or instance methods.
5. They can accept parameters and return values.
6. The `main()` method is static so the Java runtime can invoke it without creating an object first.

## 8. Why Can't a Static Method Directly Access Non-Static Members?

A non-static member belongs to an object, while a static method belongs to the class.

A static method does not automatically have a particular object to work with.

Example:

```java
public class Main {

    int number = 10;

    static void display() {
        // System.out.println(number); // Error
    }

    public static void main(String[] args) {
        Main obj = new Main();

        System.out.println(obj.number);
    }
}
```

**Output:**

```text
10
```

To access an instance variable, we need an object.

We can also access it through an object inside a static method:

```java
public class Main {

    int number = 10;

    static void display() {
        Main obj = new Main();
        System.out.println(obj.number);
    }

    public static void main(String[] args) {
        display();
    }
}
```

**Output:**

```text
10
```

## 9. Static Methods vs Instance Methods

| Static Method | Instance Method |
|---|---|
| Belongs to the class | Belongs to an object |
| Declared using `static` | Declared without `static` |
| Can be called using the class name | Usually called using an object |
| Does not require an object for invocation | Requires an object for invocation |
| Cannot directly access instance members | Can directly access static and instance members |

## 10. Real-Life Example

Consider a calculator.

An addition operation does not need to store separate information in a calculator object. We can use a static method to perform the calculation.

```java
public class Calculator {

    static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        int result = Calculator.add(15, 25);

        System.out.println("Result = " + result);
    }
}
```

**Output:**

```text
Result = 40
```

## 11. Common Mistakes

### Mistake 1: Accessing an instance variable directly

Incorrect:

```java
int number = 10;

static void display() {
    System.out.println(number);
}
```

Correct:

```java
int number = 10;

static void display() {
    Main obj = new Main();
    System.out.println(obj.number);
}
```

### Mistake 2: Creating an object unnecessarily

A static method can be called directly using its class name.

```java
Main.display();
```

There is no need to create an object just to invoke a static method.

## 12. Summary

A static method belongs to the class rather than an individual object.

It is declared using the `static` keyword and can be called using the class name without creating an object.

Static methods are useful for operations that do not depend on the state of a particular object.

---

**Previous Topic:** [Methods with and Without Return Values](07-Methods-with-and-without-Return-Values.md)

**Next Topic:** [Instance Methods](09-Instance-Methods.md)
