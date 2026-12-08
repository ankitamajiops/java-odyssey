# Abstraction in Java

## 1. Introduction

Abstraction is one of the four fundamental pillars of Object-Oriented Programming (OOP).

**Abstraction means hiding implementation details and showing only the essential features of an object.**

It focuses on what an object does rather than how it does it.

### Real-World Example

Consider an ATM machine.

When you withdraw money:
- You insert your card.
- Enter your PIN.
- Select the withdrawal option.
- Enter the amount.
- Receive your money.

You do not need to understand the internal banking operations or how the ATM communicates with the bank's server.

The ATM hides these internal implementation details and provides a simple interface to the user.

This is an example of abstraction.

---

## 2. Why Do We Need Abstraction?

Abstraction makes programs easier to understand, maintain, and modify.

Its main advantages include:

1. **Reduces complexity:** Users interact with essential features instead of complicated internal code.
2. **Hides implementation details:** Internal operations remain hidden from users.
3. **Improves maintainability:** Internal implementation can change without necessarily changing how users interact with it.
4. **Improves code organization:** Programs can be divided into clear responsibilities.
5. **Supports flexibility:** Different classes can provide different implementations of the same abstract behavior.

---

## 3. How Is Abstraction Achieved in Java?

Java primarily provides two ways to achieve abstraction:

1. Abstract classes.
2. Interfaces.

Both allow us to define what an object should do while leaving implementation details to other classes where appropriate.

We will study abstract classes and interfaces in the next topics.

---

## 4. Abstraction Using an Abstract Class

An abstract class is a class declared using the `abstract` keyword.

It can contain:
- Abstract methods.
- Concrete methods.
- Variables.
- Constructors.
- Static methods.

An abstract class cannot be instantiated directly.

### Example

```java
abstract class Vehicle {

    abstract void start();

    void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Car extends Vehicle {

    @Override
    void start() {
        System.out.println("Car starts with a key");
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
Car starts with a key
Vehicle stopped
```

### Explanation

- `Vehicle` is an abstract class.
- `start()` is an abstract method because it has no method body.
- `stop()` is a concrete method because it has a method body.
- `Car` extends `Vehicle`.
- `Car` provides the implementation of `start()`.
- We create an object of `Car`, not `Vehicle`.

The abstract class defines the required behavior, while the child class provides its implementation.

---

## 5. Abstraction Using an Interface

An interface defines a contract that implementing classes agree to follow.

It can declare abstract methods and can also contain other supported members, such as default, static, and private methods.

### Example

```java
interface Payment {

    void pay();
}

class UpiPayment implements Payment {

    @Override
    public void pay() {
        System.out.println("Payment through UPI");
    }
}

public class Main {

    public static void main(String[] args) {

        UpiPayment p = new UpiPayment();

        p.pay();
    }
}
```

**Output:**

```text
Payment through UPI
```

### Explanation

- `Payment` is an interface.
- It declares the `pay()` method.
- `UpiPayment` implements the interface.
- The class provides the implementation of `pay()`.
- The `public` keyword is required because interface abstract methods are implicitly public.

The interface specifies what the implementing class must provide without requiring a particular implementation.

---

## 6. Abstraction vs Encapsulation

Abstraction and encapsulation are both important OOP concepts, but they solve different problems.

| Abstraction | Encapsulation |
|---|---|
| Hides implementation details | Protects data by controlling access |
| Focuses on what an object does | Focuses on how data and methods are organized and accessed |
| Commonly achieved using abstract classes and interfaces | Commonly achieved using private fields and controlled methods |
| Reduces complexity | Helps maintain data integrity |

### Example of Abstraction

A user operates an ATM without knowing its internal processing.

### Example of Encapsulation

A bank account keeps its balance private and allows controlled access through methods.

---

## 7. Abstract Class vs Interface

Both abstract classes and interfaces help achieve abstraction, but they have different capabilities.

| Abstract Class | Interface |
|---|---|
| Declared using `abstract class` | Declared using `interface` |
| A class extends an abstract class | A class implements an interface |
| Can have instance variables | Fields are implicitly `public static final` |
| Can have constructors | Cannot have constructors |
| Can contain abstract and concrete methods | Can contain abstract, default, static, and private methods |
| A class can extend only one class | A class can implement multiple interfaces |

We will explore these differences in detail in the upcoming guides.

---

## 8. Important Rules of Abstraction

1. An abstract class is declared using the `abstract` keyword.
2. An abstract class cannot be instantiated directly.
3. An abstract class can contain both abstract and concrete methods.
4. An abstract method does not have a method body.
5. A concrete subclass must implement inherited abstract methods unless the subclass is also abstract.
6. An interface can define a contract for implementing classes.
7. A class uses `extends` to inherit an abstract class.
8. A class uses `implements` to implement an interface.

---

## 9. Common Mistakes

### Mistake 1: Trying to Create an Abstract Class Object

```java
abstract class Animal {
    abstract void sound();
}

// Invalid:
// Animal a = new Animal();
```

An abstract class cannot be instantiated directly.

### Mistake 2: Forgetting to Implement Abstract Methods

A concrete subclass must implement all inherited abstract methods.

Otherwise, the subclass must also be declared abstract.

### Mistake 3: Confusing Abstraction with Encapsulation

- Abstraction hides implementation complexity.
- Encapsulation controls access to data.

### Mistake 4: Forgetting the `public` Modifier in Interface Implementations

Interface abstract methods are implicitly public.

Therefore, their implementations cannot reduce visibility.

Correct:

```java
interface Shape {
    void draw();
}

class Circle implements Shape {

    @Override
    public void draw() {
        System.out.println("Drawing circle");
    }
}
```

---

## 10. Best Practices

- Use abstraction to expose only the behavior that users need.
- Use abstract classes when related classes share common state or implementation.
- Use interfaces when different classes should follow a common contract.
- Keep abstract methods focused and meaningful.
- Avoid unnecessary abstraction that makes simple programs harder to understand.
- Give methods and classes clear names that describe their responsibilities.

---

## 11. Summary

- Abstraction is one of the four pillars of OOP.
- It hides implementation details and exposes essential functionality.
- Java mainly achieves abstraction using abstract classes and interfaces.
- Abstract classes can contain abstract and concrete methods.
- Interfaces define contracts that implementing classes follow.
- Abstraction helps reduce complexity and improve maintainability.
- Abstraction and encapsulation are related but different concepts.

**Remember:** Abstraction focuses on what an object does, not the internal details of how it does it.

---

## Navigation

- Previous: [Compile-Time and Runtime Polymorphism](13-Compile-Time-and-Runtime-Polymorphism.md)
- Next: [Abstract Classes in Java](15-Abstract-Classes.md)
- [Back to OOP README](README.md)
