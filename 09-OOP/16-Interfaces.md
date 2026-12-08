# Interfaces in Java

## 1. Introduction

An interface is a reference type in Java that defines a contract that classes can implement.

It specifies what behavior a class should provide without requiring one particular implementation.

Interfaces are an important part of abstraction and polymorphism in Java.

**In simple words:** An interface tells a class what it must do, while the implementing class provides the implementation.

### Real-World Example

Consider a remote control.

A remote control has buttons such as:
- Power
- Volume up
- Volume down

Different devices may respond differently to these buttons, but they follow the same basic contract.

Similarly, Java interfaces define common behavior that different classes can implement in their own ways.

---

## 2. Why Do We Need Interfaces?

Interfaces are useful because they:

1. Support abstraction.
2. Allow unrelated classes to follow a common contract.
3. Support multiple inheritance of type.
4. Improve code flexibility.
5. Support runtime polymorphism.
6. Reduce dependency on specific implementations.
7. Make programs easier to extend and maintain.

---

## 3. Declaring an Interface

An interface is declared using the `interface` keyword.

### Syntax

```java
interface InterfaceName {

    // Abstract method
    void methodName();
}
```

A class uses the `implements` keyword to implement an interface.

### Example

```java
interface Animal {

    void sound();
}

class Dog implements Animal {

    @Override
    public void sound() {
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

- `Animal` is an interface.
- `sound()` is an abstract method.
- `Dog` implements the `Animal` interface.
- `Dog` provides the implementation of `sound()`.
- The method implementation must be `public` because interface abstract methods are implicitly public.

---

## 4. Interface Abstract Methods

By default, an ordinary method declared in an interface without a body is implicitly:

- `public`
- `abstract`

### Example

```java
interface Vehicle {

    void start();
}
```

The declaration above is equivalent to:

```java
interface Vehicle {

    public abstract void start();
}
```

When a concrete class implements this interface, it must provide a public implementation of the method.

---

## 5. Implementing an Interface

A class implements an interface using the `implements` keyword.

### Example

```java
interface Printable {

    void print();
}

class Document implements Printable {

    @Override
    public void print() {
        System.out.println("Printing document");
    }
}

public class Main {

    public static void main(String[] args) {

        Document d = new Document();

        d.print();
    }
}
```

**Output:**

```text
Printing document
```

### Explanation

The `Document` class agrees to follow the contract defined by `Printable`.

Therefore, it provides an implementation of the `print()` method.

---

## 6. Multiple Methods in an Interface

An interface can declare multiple methods.

A concrete class implementing that interface must implement all inherited abstract methods.

### Example

```java
interface SmartDevice {

    void turnOn();

    void turnOff();

    void connectToWiFi();
}

class SmartPhone implements SmartDevice {

    @Override
    public void turnOn() {
        System.out.println("Phone turned on");
    }

    @Override
    public void turnOff() {
        System.out.println("Phone turned off");
    }

    @Override
    public void connectToWiFi() {
        System.out.println("Connected to WiFi");
    }
}

public class Main {

    public static void main(String[] args) {

        SmartPhone phone = new SmartPhone();

        phone.turnOn();
        phone.connectToWiFi();
        phone.turnOff();
    }
}
```

**Output:**

```text
Phone turned on
Connected to WiFi
Phone turned off
```

---

## 7. Interface Variables

Variables declared in an interface are implicitly:

- `public`
- `static`
- `final`

This means they are constants.

### Example

```java
interface Constants {

    int MAX_VALUE = 100;
}

public class Main {

    public static void main(String[] args) {

        System.out.println(Constants.MAX_VALUE);
    }
}
```

**Output:**

```text
100
```

The declaration:

```java
int MAX_VALUE = 100;
```

is equivalent to:

```java
public static final int MAX_VALUE = 100;
```

Since the variable is final, its value cannot be changed after initialization.

For example, this is invalid:

```java
// Constants.MAX_VALUE = 200;
```

---

## 8. Default Methods in Interfaces

Java 8 introduced default methods in interfaces.

A default method contains an implementation and is declared using the `default` keyword.

### Example

```java
interface Vehicle {

    void start();

    default void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Car implements Vehicle {

    @Override
    public void start() {
        System.out.println("Car started");
    }
}

public class Main {

    public static void main(String[] args) {

        Car c = new Car();

        c.start();
        c.stop();
    }
}
```

**Output:**

```text
Car started
Vehicle stopped
```

### Explanation

- `start()` is an abstract method.
- `stop()` is a default method.
- `Car` implements `start()`.
- `Car` inherits the default implementation of `stop()`.

A class can also override a default method if it needs different behavior.

---

## 9. Static Methods in Interfaces

Java 8 also introduced static methods in interfaces.

A static method belongs to the interface itself and is called using the interface name.

### Example

```java
interface Calculator {

    static void information() {
        System.out.println("This is a calculator interface");
    }
}

public class Main {

    public static void main(String[] args) {

        Calculator.information();
    }
}
```

**Output:**

```text
This is a calculator interface
```

**Important:** Interface static methods are not inherited as instance methods by implementing classes. They are called using the interface name.

---

## 10. Private Methods in Interfaces

Java 9 introduced private methods in interfaces.

They help avoid repeating common code inside default and static methods.

### Example

```java
interface Greeting {

    private void message() {
        System.out.println("Welcome to Java");
    }

    default void greet() {
        message();
        System.out.println("Have a nice day");
    }
}

class User implements Greeting {
}

public class Main {

    public static void main(String[] args) {

        User u = new User();

        u.greet();
    }
}
```

**Output:**

```text
Welcome to Java
Have a nice day
```

### Explanation

- `message()` is a private interface method.
- It is used internally by `greet()`.
- The implementing class cannot call `message()` directly.
- The class can use the public default method `greet()`.

---

## 11. Interface Reference Variables

An interface reference can refer to an object of a class that implements that interface.

This supports runtime polymorphism.

### Example

```java
interface Animal {

    void sound();
}

class Dog implements Animal {

    @Override
    public void sound() {
        System.out.println("Dog barks");
    }
}

class Cat implements Animal {

    @Override
    public void sound() {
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

The reference variable `a` has type `Animal`.

However, it can refer to different objects whose classes implement `Animal`.

The implementation of the overridden instance method is selected according to the actual object at runtime.

---

## 12. Important Rules of Interfaces

1. An interface is declared using the `interface` keyword.
2. A class implements an interface using `implements`.
3. An interface cannot be instantiated directly.
4. A class can implement multiple interfaces.
5. Interface fields are implicitly `public static final`.
6. Ordinary abstract interface methods are implicitly `public abstract`.
7. A concrete implementing class must implement all inherited abstract methods.
8. An implementing method cannot reduce the visibility of a public interface method.
9. Interfaces can contain default and static methods.
10. Java 9 introduced private interface methods.
11. An interface can extend one or more interfaces.
12. An interface cannot extend a class.

---

## 13. Common Mistakes

### Mistake 1: Using `extends` Instead of `implements`

Incorrect:

```java
// class Dog extends AnimalInterface
```

Correct:

```java
class Dog implements AnimalInterface {
}
```

A class implements an interface.

### Mistake 2: Forgetting the `public` Modifier

Incorrect:

```java
interface Animal {
    void sound();
}

class Dog implements Animal {

    // Invalid: weaker access than public
    // void sound() {
    // }
}
```

Correct:

```java
class Dog implements Animal {

    @Override
    public void sound() {
        System.out.println("Dog barks");
    }
}
```

### Mistake 3: Trying to Change an Interface Variable

Interface fields are constants because they are implicitly final.

They cannot be reassigned.

### Mistake 4: Trying to Create an Interface Object

An interface cannot be instantiated directly.

Instead, create an object of a class that implements it.

### Mistake 5: Calling an Interface Static Method Through an Object

Call an interface static method using its interface name.

```java
Calculator.information();
```

---

## 14. Best Practices

- Use interfaces to define common contracts.
- Keep interfaces focused on related responsibilities.
- Use meaningful method names.
- Prefer interfaces when multiple unrelated classes need similar behavior.
- Use default methods carefully when adding shared behavior.
- Avoid adding unrelated methods to a single interface.
- Program against interface types when it improves flexibility.

---

## 15. Summary

- An interface defines a contract for implementing classes.
- It is declared using the `interface` keyword.
- Classes use `implements` to implement interfaces.
- Interface abstract methods are implicitly public and abstract.
- Interface variables are implicitly public, static, and final.
- Interfaces support default, static, and private methods.
- A class can implement multiple interfaces.
- Interface references support runtime polymorphism.

**Remember:** An interface defines what a class should do, while the implementing class decides how to do it.

---

## Navigation

- Previous: [Abstract Classes in Java](15-Abstract-Classes.md)
- Next: [Multiple Inheritance Using Interfaces](17-Multiple-Inheritance-Using-Interfaces.md)
- [Back to OOP README](README.md)
