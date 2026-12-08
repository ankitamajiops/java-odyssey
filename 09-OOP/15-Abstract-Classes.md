# Abstract Classes in Java

## 1. Introduction

An abstract class is a class declared using the `abstract` keyword.

It is used when we want to provide a common structure for related classes while allowing subclasses to implement specific behavior.

An abstract class can contain:

- Abstract methods.
- Concrete methods.
- Instance variables.
- Static variables.
- Constructors.
- Static methods.

**Important:** An abstract class cannot be instantiated directly.

---

## 2. Syntax of an Abstract Class

```java
abstract class ClassName {

    // Abstract method
    abstract void methodName();

    // Concrete method
    void display() {
        System.out.println("This is a concrete method");
    }
}
```

### Explanation

- `abstract` is the keyword used to declare an abstract class.
- `ClassName` is the name of the class.
- An abstract method has no method body.
- A concrete method has a method body.

---

## 3. Abstract Methods

An abstract method is a method declared without an implementation.

It is declared using the `abstract` keyword.

### Syntax

```java
abstract void display();
```

Notice that an abstract method ends with a semicolon because it does not contain a method body.

### Example

```java
abstract class Animal {

    abstract void sound();
}
```

Here, `sound()` is an abstract method.

It tells subclasses that they must provide their own implementation if they are concrete classes.

---

## 4. Concrete Methods in Abstract Classes

A concrete method is a method that has a complete implementation.

An abstract class can contain both abstract and concrete methods.

### Example

```java
abstract class Animal {

    abstract void sound();

    void sleep() {
        System.out.println("Animal is sleeping");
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
        d.sleep();
    }
}
```

**Output:**

```text
Dog barks
Animal is sleeping
```

### Explanation

- `Animal` is an abstract class.
- `sound()` is an abstract method.
- `sleep()` is a concrete method.
- `Dog` extends `Animal`.
- `Dog` implements the abstract `sound()` method.
- The inherited `sleep()` method can be used directly.

---

## 5. Creating an Abstract Class Object

An abstract class cannot be instantiated directly.

### Invalid Example

```java
abstract class Vehicle {

    abstract void start();
}

public class Main {

    public static void main(String[] args) {

        // Invalid
        // Vehicle v = new Vehicle();
    }
}
```

The following statement is not allowed:

```java
Vehicle v = new Vehicle();
```

This is because an abstract class may contain methods without implementations.

However, an abstract class reference can refer to an object of its concrete subclass.

### Valid Example

```java
abstract class Vehicle {

    abstract void start();
}

class Car extends Vehicle {

    @Override
    void start() {
        System.out.println("Car starts");
    }
}

public class Main {

    public static void main(String[] args) {

        Vehicle v = new Car();

        v.start();
    }
}
```

**Output:**

```text
Car starts
```

### Explanation

- `Vehicle` is an abstract class.
- `Car` is a concrete subclass.
- We create an object of `Car`.
- The reference variable `v` has type `Vehicle`.
- The overridden `start()` method of `Car` executes.

This also demonstrates runtime polymorphism.

---

## 6. Abstract Class with Constructors

An abstract class can have constructors.

Although we cannot create an abstract class object directly, its constructor executes when a subclass object is created.

### Example

```java
abstract class Animal {

    Animal() {
        System.out.println("Animal constructor called");
    }

    abstract void sound();
}

class Dog extends Animal {

    Dog() {
        System.out.println("Dog constructor called");
    }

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
Animal constructor called
Dog constructor called
Dog barks
```

### Explanation

When `new Dog()` executes:

1. The constructor of the parent class `Animal` executes first.
2. The constructor of the child class `Dog` executes next.
3. The `sound()` method is called.

The parent constructor helps initialize the inherited part of the child object.

---

## 7. Abstract Class with Instance Variables

An abstract class can contain instance variables.

These variables can be inherited by subclasses according to their access modifiers.

### Example

```java
abstract class Employee {

    String name;
    int id;

    Employee(String name, int id) {
        this.name = name;
        this.id = id;
    }

    abstract void calculateSalary();

    void displayDetails() {
        System.out.println("Name: " + name);
        System.out.println("ID: " + id);
    }
}

class Developer extends Employee {

    Developer(String name, int id) {
        super(name, id);
    }

    @Override
    void calculateSalary() {
        System.out.println("Salary calculation for developer");
    }
}

public class Main {

    public static void main(String[] args) {

        Developer d = new Developer("Rahul", 101);

        d.displayDetails();
        d.calculateSalary();
    }
}
```

**Output:**

```text
Name: Rahul
ID: 101
Salary calculation for developer
```

### Explanation

- `Employee` contains the common employee details.
- Its constructor initializes the name and ID.
- `calculateSalary()` is abstract because different employee types may calculate salary differently.
- `Developer` provides its own implementation.

---

## 8. Abstract Class with Static Methods

An abstract class can contain static methods.

Static methods belong to the class rather than individual objects.

### Example

```java
abstract class Shape {

    static void information() {
        System.out.println("This class represents shapes");
    }

    abstract void area();
}

class Circle extends Shape {

    @Override
    void area() {
        System.out.println("Calculating circle area");
    }
}

public class Main {

    public static void main(String[] args) {

        Shape.information();

        Circle c = new Circle();
        c.area();
    }
}
```

**Output:**

```text
This class represents shapes
Calculating circle area
```

The static method is called using the class name, while the implemented instance method is called using an object.

---

## 9. Rules of Abstract Classes

1. An abstract class must be declared using the `abstract` keyword.
2. An abstract class cannot be instantiated directly.
3. An abstract class can contain abstract and concrete methods.
4. An abstract class can contain constructors.
5. An abstract class can contain instance and static variables.
6. An abstract class can contain static methods.
7. An abstract method cannot have a method body.
8. An abstract method cannot be declared `private`, `static`, or `final`.
9. A concrete subclass must implement all inherited abstract methods.
10. If a subclass does not implement all inherited abstract methods, it must also be declared abstract.
11. An abstract class can extend another abstract or concrete class.
12. An abstract class can implement interfaces.

---

## 10. Abstract Class vs Concrete Class

| Abstract Class | Concrete Class |
|---|---|
| Declared using `abstract` | Does not need the `abstract` keyword |
| Cannot be instantiated directly | Can be instantiated |
| Can contain abstract methods | Cannot contain abstract methods |
| Can contain concrete methods | Contains implemented methods |
| May require subclasses to implement abstract behavior | Provides complete implementations of its inherited abstract methods |

---

## 11. Common Mistakes

### Mistake 1: Trying to Instantiate an Abstract Class

```java
abstract class Animal {
}

// Invalid:
// Animal a = new Animal();
```

An abstract class cannot be instantiated directly.

### Mistake 2: Forgetting to Implement Abstract Methods

```java
abstract class Animal {

    abstract void sound();
}

// Invalid if Dog is concrete:
// class Dog extends Animal {
// }
```

A concrete subclass must implement the inherited abstract method.

### Mistake 3: Declaring an Abstract Method as Private

```java
abstract class Example {

    // Invalid:
    // private abstract void display();
}
```

A private method cannot be overridden by a subclass.

### Mistake 4: Giving an Abstract Method a Body

An abstract method is declared without a method body.

```java
abstract class Example {

    abstract void display();
}
```

---

## 12. Best Practices

- Use abstract classes when related classes share common state or behavior.
- Put common fields and reusable methods in the abstract parent class.
- Keep abstract methods focused on behavior that subclasses must provide.
- Use constructors to initialize shared fields.
- Avoid declaring a class abstract if it does not need to represent an incomplete base type.
- Prefer interfaces when unrelated classes need to follow a common contract.

---

## 13. Summary

- An abstract class is declared using the `abstract` keyword.
- It cannot be instantiated directly.
- It can contain abstract and concrete methods.
- It can have constructors, variables, and static methods.
- Concrete subclasses must implement inherited abstract methods.
- Abstract class constructors execute during subclass object creation.
- Abstract classes help create a common structure for related classes.

**Remember:** An abstract class provides a common foundation while allowing subclasses to complete the required behavior.

---

## Navigation

- Previous: [Abstraction in Java](14-Abstraction.md)
- Next: [Interfaces in Java](16-Interfaces.md)
- [Back to OOP README](README.md)
