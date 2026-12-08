# Compile-Time and Runtime Polymorphism in Java

## 1. Introduction

Polymorphism is one of the four fundamental pillars of Object-Oriented Programming (OOP).

It means **one thing having many forms**.

Java mainly supports two types of polymorphism:

1. Compile-Time Polymorphism
2. Runtime Polymorphism

The main difference is when Java determines which method should be executed.

- In compile-time polymorphism, the compiler selects the method.
- In runtime polymorphism, the JVM selects the overridden method implementation based on the actual object.

---

## 2. Compile-Time Polymorphism

**Compile-time polymorphism** occurs when the compiler determines which method should be called during compilation.

It is commonly achieved through **method overloading**.

### What is Method Overloading?

Method overloading means defining multiple methods with the same name but different parameter lists.

The methods can differ in:

- Number of parameters.
- Types of parameters.
- Order of parameter types.

### Example 1: Different Number of Parameters

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}

public class Main {

    public static void main(String[] args) {

        Calculator c = new Calculator();

        System.out.println(c.add(10, 20));
        System.out.println(c.add(10, 20, 30));
    }
}
```

**Output:**

```text
30
60
```

### Explanation

The `Calculator` class contains two methods named `add()`.

- The first method accepts two integers.
- The second method accepts three integers.

The compiler selects the appropriate method based on the number of arguments.

### Example 2: Different Parameter Types

```java
class Display {

    void show(int a) {
        System.out.println("Integer: " + a);
    }

    void show(String a) {
        System.out.println("String: " + a);
    }

    void show(double a) {
        System.out.println("Double: " + a);
    }
}

public class Main {

    public static void main(String[] args) {

        Display d = new Display();

        d.show(10);
        d.show("Java");
        d.show(5.5);
    }
}
```

**Output:**

```text
Integer: 10
String: Java
Double: 5.5
```

### Explanation

All three methods have the same name, `show()`.

However, their parameter types are different.

The compiler selects the matching method based on the supplied argument.

### Example 3: Different Order of Parameters

```java
class Example {

    void display(int a, String b) {
        System.out.println("Integer first: " + a + ", " + b);
    }

    void display(String a, int b) {
        System.out.println("String first: " + a + ", " + b);
    }
}

public class Main {

    public static void main(String[] args) {

        Example e = new Example();

        e.display(10, "Java");
        e.display("Java", 20);
    }
}
```

**Output:**

```text
Integer first: 10, Java
String first: Java, 20
```

The order of parameter types is different, so these are valid overloaded methods.

---

## 3. Important Rules of Method Overloading

1. The method name must be the same.
2. The parameter list must be different.
3. The number of parameters can be different.
4. The parameter types can be different.
5. The order of parameter types can be different.
6. Changing only the return type does not create a valid overload.
7. Overloading can occur within the same class.
8. Inheritance is not required for method overloading.

### Invalid Example: Changing Only the Return Type

```java
class Example {

    int add(int a, int b) {
        return a + b;
    }

    // Invalid: same name and parameter list
    // double add(int a, int b) {
    //     return a + b;
    // }
}
```

Java cannot distinguish these methods based only on their return types.

---

## 4. Runtime Polymorphism

**Runtime polymorphism** occurs when the JVM determines which overridden instance method should execute at runtime.

It is commonly achieved through **method overriding**.

### What is Method Overriding?

Method overriding occurs when a child class provides its own implementation of an inherited method.

### Example

```java
class Animal {

    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {

    public static void main(String[] args) {

        Dog d = new Dog();

        d.sound();
    }
}
```

**Output:**

```text
Dog barks
```

### Explanation

- `Animal` is the parent class.
- `Dog` is the child class.
- `Dog` overrides the `sound()` method.
- The `Dog` implementation executes when `d.sound()` is called.

---

## 5. Runtime Polymorphism Using Parent Class References

A parent class reference can refer to an object of its child class.

This is one of the most important features of runtime polymorphism.

### Example

```java
class Animal {

    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {

    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

public class Main {

    public static void main(String[] args) {

        Animal a;

        a = new Dog();
        a.sound();

        a = new Cat();
        a.sound();
    }
}
```

**Output:**

```text
Dog barks
Cat meows
```

### Explanation

First:

```java
Animal a = new Dog();
```

The reference type is `Animal`, but the actual object is `Dog`.

When `a.sound()` executes, Java calls the overridden method in `Dog`.

Next:

```java
a = new Cat();
a.sound();
```

The reference now points to a `Cat` object, so the `Cat` implementation executes.

This method selection happens at runtime.

---

## 6. Dynamic Method Dispatch

**Dynamic method dispatch** is the mechanism through which Java selects the overridden method implementation at runtime.

### Example

```java
class Parent {

    void display() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {

    @Override
    void display() {
        System.out.println("Child method");
    }
}

public class Main {

    public static void main(String[] args) {

        Parent p = new Child();

        p.display();
    }
}
```

**Output:**

```text
Child method
```

### Explanation

- `p` is a reference of type `Parent`.
- The actual object is created from `Child`.
- Both classes have a `display()` method.
- The JVM executes the overridden method belonging to `Child`.

This is dynamic method dispatch.

---

## 7. Difference Between Compile-Time and Runtime Polymorphism

| Compile-Time Polymorphism | Runtime Polymorphism |
|---|---|
| Method selection occurs during compilation | Overridden method selection occurs at runtime |
| Commonly achieved through overloading | Commonly achieved through overriding |
| Does not require inheritance | Requires an overriding relationship |
| Parameter lists must differ | Method name and parameter list must match |
| Based on the arguments and applicable method signatures | Based on the actual object type |
| Also called static polymorphism | Also called dynamic polymorphism |

---

## 8. Real-World Example

Consider a payment application that supports different payment methods.

Each payment method can perform a payment operation differently.

```java
class Payment {

    void pay() {
        System.out.println("Processing payment");
    }
}

class UpiPayment extends Payment {

    @Override
    void pay() {
        System.out.println("Payment through UPI");
    }
}

class CardPayment extends Payment {

    @Override
    void pay() {
        System.out.println("Payment through Card");
    }
}

public class Main {

    public static void main(String[] args) {

        Payment p;

        p = new UpiPayment();
        p.pay();

        p = new CardPayment();
        p.pay();
    }
}
```

**Output:**

```text
Payment through UPI
Payment through Card
```

### Explanation

- `Payment` is the parent class.
- `UpiPayment` and `CardPayment` are child classes.
- Both child classes override `pay()`.
- A common parent reference can work with different payment objects.

This demonstrates how runtime polymorphism makes a program flexible.

---

## 9. Important Points to Remember

1. Java supports compile-time and runtime polymorphism.
2. Method overloading is a common example of compile-time polymorphism.
3. Method overriding is a common example of runtime polymorphism.
4. Overloading does not require inheritance.
5. Ordinary class-based overriding requires inheritance.
6. Runtime polymorphism works through overridden instance methods.
7. Static methods are hidden rather than overridden.
8. Constructors cannot be overridden.
9. The reference type determines which members are accessible at compile time.
10. The actual object type determines which overridden instance method executes.

---

## 10. Common Mistakes

### Mistake 1: Thinking Return Type Alone Creates Overloading

Changing only the return type does not create a valid overloaded method.

### Mistake 2: Confusing Overloading and Overriding

- Overloading: Same method name, different parameter lists.
- Overriding: Child class provides a new implementation of an inherited method.

### Mistake 3: Thinking Runtime Polymorphism Applies to Every Method

Runtime method dispatch applies to overridden instance methods, not constructors or static methods.

### Mistake 4: Confusing Reference Type and Object Type

```java
Animal a = new Dog();
```

- Reference type: `Animal`
- Actual object type: `Dog`

These two types have different roles.

### Mistake 5: Assuming Inheritance Is Required for Overloading

Overloading can happen inside a single class without inheritance.

---

## 11. Best Practices

- Use method overloading when similar operations need different parameter lists.
- Use method overriding when child classes need specialized behavior.
- Add `@Override` to overridden methods.
- Keep overloaded methods logically related.
- Use parent class or interface references when working with multiple implementations.
- Avoid unnecessary inheritance relationships.

---

## 12. Summary

- Compile-time polymorphism is commonly achieved through method overloading.
- Runtime polymorphism is commonly achieved through method overriding.
- The compiler selects an overloaded method during compilation.
- The JVM selects an overridden instance method at runtime.
- Method overloading does not require inheritance.
- Runtime polymorphism commonly uses parent references and child objects.
- Dynamic method dispatch enables flexible method execution.

**Remember:** Compile-time polymorphism is associated with overloading, while runtime polymorphism is associated with overriding.

---

## Navigation

- Previous: [Polymorphism in Java](12-Polymorphism.md)
- Next: [Abstraction in Java](14-Abstraction.md)
- [Back to OOP README](README.md)
