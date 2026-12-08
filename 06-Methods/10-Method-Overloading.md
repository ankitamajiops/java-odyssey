# Method Overloading in Java

## 1. Introduction

Method overloading is a feature in Java that allows a class to have multiple methods with the same name but different parameter lists.

It helps us perform similar operations using the same method name with different inputs.

This is an example of **compile-time polymorphism** because the compiler determines which overloaded method should be called based on the arguments.

## 2. Why Do We Need Method Overloading?

Suppose we want to calculate the sum of two numbers and three numbers.

Without method overloading, we might create different method names:

```java
static int addTwo(int a, int b) {
    return a + b;
}

static int addThree(int a, int b, int c) {
    return a + b + c;
}
```

Using method overloading, we can use the same method name:

```java
static int add(int a, int b) {
    return a + b;
}

static int add(int a, int b, int c) {
    return a + b + c;
}
```

This makes the code easier to understand and organize.

## 3. Ways to Achieve Method Overloading

Method overloading can be achieved in three common ways.

### A. Different Number of Parameters

Methods can have the same name but different numbers of parameters.

```java
public class Main {

    static int add(int a, int b) {
        return a + b;
    }

    static int add(int a, int b, int c) {
        return a + b + c;
    }

    public static void main(String[] args) {
        System.out.println(add(10, 20));
        System.out.println(add(10, 20, 30));
    }
}
```

**Output:**

```text
30
60
```

### B. Different Types of Parameters

Methods can have the same name and number of parameters but different parameter types.

```java
public class Main {

    static int add(int a, int b) {
        return a + b;
    }

    static double add(double a, double b) {
        return a + b;
    }

    public static void main(String[] args) {
        System.out.println(add(10, 20));
        System.out.println(add(10.5, 20.5));
    }
}
```

**Output:**

```text
30
31.0
```

### C. Different Order of Parameters

Methods can also be overloaded by changing the order of parameter types.

```java
public class Main {

    static void display(int number, String name) {
        System.out.println(number + " " + name);
    }

    static void display(String name, int number) {
        System.out.println(name + " " + number);
    }

    public static void main(String[] args) {
        display(10, "Ankita");
        display("Rahul", 20);
    }
}
```

**Output:**

```text
10 Ankita
Rahul 20
```

The parameter types appear in a different order, so these are valid overloaded methods.

## 4. Method Signature

A method signature consists of:

- Method name.
- Number of parameters.
- Types of parameters.
- Order of parameter types.

For example:

```java
static void display(int a, String b)
```

Its method signature is:

```text
display(int, String)
```

The return type is not part of the method signature.

## 5. Can We Overload Methods by Changing Only the Return Type?

No. Java does not allow method overloading by changing only the return type.

**Incorrect example:**

```java
public class Main {

    static int add(int a, int b) {
        return a + b;
    }

    static double add(int a, int b) {
        return a + b;
    }
}
```

Both methods have the same name and parameter types. Their only difference is the return type.

This causes a compilation error because Java cannot distinguish between these two method declarations.

## 6. Method Overloading with Static and Instance Methods

A static method and an instance method can have the same name if their parameter lists are different.

```java
public class Main {

    static void display(int number) {
        System.out.println("Static: " + number);
    }

    void display(String name) {
        System.out.println("Instance: " + name);
    }

    public static void main(String[] args) {
        Main.display(10);

        Main obj = new Main();
        obj.display("Ankita");
    }
}
```

**Output:**

```text
Static: 10
Instance: Ankita
```

The methods are overloaded because their parameter types are different.

## 7. How Does Java Select an Overloaded Method?

When a method is called, Java examines the supplied arguments and selects the most appropriate matching method.

```java
public class Main {

    static void display(int number) {
        System.out.println("Integer: " + number);
    }

    static void display(double number) {
        System.out.println("Double: " + number);
    }

    public static void main(String[] args) {
        display(10);
        display(10.5);
    }
}
```

**Output:**

```text
Integer: 10
Double: 10.5
```

The integer argument selects the `int` version, while the decimal argument selects the `double` version.

Java's overload resolution has rules for exact matches, primitive widening, boxing, and other conversions. These will be studied in the next topic.

## 8. Advantages of Method Overloading

1. Improves code readability.
2. Allows the same method name to handle different inputs.
3. Makes related operations easier to organize.
4. Supports compile-time polymorphism.
5. Reduces the need to create multiple method names for similar tasks.

## 9. Common Mistakes

### Mistake 1: Changing only the return type

Incorrect:

```java
static int calculate(int a) {
    return a;
}

static double calculate(int a) {
    return a;
}
```

Changing only the return type does not create a valid overload.

### Mistake 2: Declaring methods with identical parameter lists

Incorrect:

```java
static void display(int a) {
    System.out.println(a);
}

static void display(int number) {
    System.out.println(number);
}
```

Changing parameter variable names does not change the method signature.

### Mistake 3: Confusing method overloading with method overriding

- Overloading: Same method name with different parameter lists.
- Overriding: A subclass provides its own implementation of an inherited instance method, subject to Java's overriding rules.

## 10. Summary

Method overloading allows multiple methods in the same class to have the same name with different parameter lists.

It can be achieved by changing the number, types, or order of parameters.

Method overloading is an example of compile-time polymorphism. Remember that changing only the return type is not sufficient to overload a method.

---

**Previous Topic:** [Instance Methods](09-Instance-Methods.md)

**Next Topic:** [Method Overloading and Type Promotion](11-Method-Overloading-and-Type-Promotion.md)
