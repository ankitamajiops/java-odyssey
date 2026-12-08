# Inheritance in Java

## 1. What is Inheritance?

**Inheritance** is one of the four fundamental pillars of Object-Oriented Programming (OOP).

It is a mechanism in Java through which one class can acquire the properties and methods of another class.

It allows us to reuse existing code instead of writing the same code again.

The class whose properties and methods are inherited is called the **parent class** or **superclass**.

The class that inherits those properties and methods is called the **child class** or **subclass**.

### Real-Life Example

Consider a general category called `Animal`.

Different animals, such as dogs and cats, share some common characteristics:

- They can eat.
- They can sleep.
- They can make sounds.

Instead of writing these common features separately for every animal, we can create a parent class called `Animal` and let `Dog` and `Cat` inherit from it.

---

## 2. Why Do We Need Inheritance?

Without inheritance, we may need to write the same methods in multiple classes.

For example:

```java
class Dog {
    void eat() {
        System.out.println("Animal is eating");
    }

    void bark() {
        System.out.println("Dog is barking");
    }
}

class Cat {
    void eat() {
        System.out.println("Animal is eating");
    }

    void meow() {
        System.out.println("Cat is meowing");
    }
}
```

Here, the `eat()` method is repeated in both classes.

Inheritance allows us to place common functionality in one parent class and reuse it in child classes.

---

## 3. Syntax of Inheritance

Java uses the `extends` keyword to implement class inheritance.

### Syntax

```java
class Parent {
    // Parent class members
}

class Child extends Parent {
    // Child class members
}
```

Here:

- `Parent` is the superclass.
- `Child` is the subclass.
- `extends` establishes the inheritance relationship.

---

## 4. Simple Example of Inheritance

```java
class Animal {

    void eat() {
        System.out.println("Animal is eating");
    }
}

class Dog extends Animal {

    void bark() {
        System.out.println("Dog is barking");
    }
}

public class Main {

    public static void main(String[] args) {

        Dog d = new Dog();

        d.eat();
        d.bark();
    }
}
```

**Output:**

```text
Animal is eating
Dog is barking
```

### Explanation

- `Animal` is the parent class.
- `Dog` is the child class.
- `Dog extends Animal` means that `Dog` inherits accessible members from `Animal`.
- `eat()` belongs to the parent class.
- `bark()` belongs to the child class.
- The `Dog` object can call both methods.

This demonstrates code reusability through inheritance.

---

## 5. Understanding Parent and Child Classes

Consider this example:

```java
class Vehicle {

    void start() {
        System.out.println("Vehicle is starting");
    }
}

class Car extends Vehicle {

    void drive() {
        System.out.println("Car is moving");
    }
}
```

Here is the relationship:

| Class | Role |
|---|---|
| `Vehicle` | Parent class |
| `Car` | Child class |

The `Car` class inherits the accessible members of `Vehicle`.

Therefore, a `Car` object can use both `start()` and `drive()`.

---

## 6. Inheritance with Variables

A child class can also access inherited fields when their access level allows it.

### Example

```java
class Person {

    String name = "Ankita";
}

class Student extends Person {

    int rollNumber = 101;

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Roll Number: " + rollNumber);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student();

        s.display();
    }
}
```

**Output:**

```text
Name: Ankita
Roll Number: 101
```

### Explanation

- `name` is declared in the parent class.
- `rollNumber` is declared in the child class.
- The child class can access the inherited `name` field because it is accessible.
- The `display()` method prints both values.

---

## 7. Inheritance and Constructors

Constructors are not inherited by child classes.

However, when a child object is created, the parent class constructor is also executed as part of object initialization.

### Example

```java
class Parent {

    Parent() {
        System.out.println("Parent constructor");
    }
}

class Child extends Parent {

    Child() {
        System.out.println("Child constructor");
    }
}

public class Main {

    public static void main(String[] args) {

        Child c = new Child();
    }
}
```

**Output:**

```text
Parent constructor
Child constructor
```

### Explanation

When `new Child()` is executed:

1. The parent constructor runs first.
2. The child constructor runs afterward.

Java automatically inserts a call to `super()` when no explicit constructor call is written and the parent has an accessible no-argument constructor.

We will study `super` in detail in a later guide.

---

## 8. The `private` Members in Inheritance

Private members of a parent class cannot be accessed directly by a child class.

### Example

```java
class Parent {

    private int number = 10;
}

class Child extends Parent {

    void display() {

        // This causes a compilation error:
        // System.out.println(number);
    }
}
```

Even though `Child` extends `Parent`, it cannot directly access the private variable `number`.

A parent class can provide a public or protected method to access its private data in a controlled way.

### Correct Approach

```java
class Parent {

    private int number = 10;

    public int getNumber() {
        return number;
    }
}

class Child extends Parent {

    void display() {
        System.out.println(getNumber());
    }
}

public class Main {

    public static void main(String[] args) {

        Child c = new Child();

        c.display();
    }
}
```

**Output:**

```text
10
```

This demonstrates how encapsulation and inheritance can work together.

---

## 9. Advantages of Inheritance

### 1. Code Reusability

Child classes can reuse accessible methods and fields from parent classes.

### 2. Reduced Code Duplication

Common functionality can be written once in a parent class.

### 3. Easy Maintenance

Changes to shared functionality can be made in the parent class.

### 4. Extensibility

Child classes can add their own variables and methods.

### 5. Supports Polymorphism

Inheritance provides a foundation for runtime polymorphism through method overriding.

---

## 10. Important Rules of Inheritance in Java

1. The `extends` keyword is used for class inheritance.
2. A Java class can directly extend only one class.
3. A child class inherits accessible members of its parent class.
4. Private members cannot be accessed directly by child classes.
5. Constructors are not inherited.
6. Constructors are executed during object initialization, beginning with the parent class.
7. A child class can add its own fields and methods.
8. A child class can override eligible inherited instance methods.

---

## 11. Common Mistakes

### Mistake 1: Using `extends` Incorrectly

Incorrect:

```java
class Dog extends {
}
```

Correct:

```java
class Dog extends Animal {
}
```

The parent class name must be specified after `extends`.

### Mistake 2: Trying to Access Private Variables Directly

Incorrect:

```java
class Parent {
    private int age = 20;
}

class Child extends Parent {
    void display() {
        // System.out.println(age);
    }
}
```

A private field cannot be accessed directly from the child class.

Use an appropriate method provided by the parent class instead.

### Mistake 3: Assuming Constructors Are Inherited

Constructors are not inherited. They are executed during object initialization through constructor chaining.

### Mistake 4: Creating Unnecessary Inheritance Relationships

Inheritance should represent a meaningful **is-a relationship**.

For example:

- Dog is an Animal.
- Car is a Vehicle.
- Student is a Person.

Do not use inheritance merely to reuse a method when the classes do not have a suitable relationship.

---

## 12. Best Practices

- Use inheritance when there is a genuine is-a relationship.
- Keep parent classes focused on common functionality.
- Avoid unnecessarily deep inheritance hierarchies.
- Use private fields and controlled access methods to protect data.
- Prefer composition when a has-a relationship is more appropriate.
- Override methods only when the child class needs different behavior.
- Avoid duplicating common functionality across related classes.

---

## 13. Summary

- Inheritance is one of the four pillars of OOP.
- It allows one class to acquire accessible members from another class.
- The `extends` keyword is used for class inheritance.
- The parent class is also called the superclass.
- The child class is also called the subclass.
- Inheritance supports code reusability.
- Constructors are not inherited, but parent constructors execute during child object initialization.
- Private members cannot be accessed directly by child classes.
- Java supports single inheritance with classes.

**Remember:** Inheritance allows a child class to reuse and extend the functionality of a parent class.

---

## Navigation

- Previous: [Getters and Setters](07-Getters-and-Setters.md)
- Next: [Types of Inheritance](09-Types-of-Inheritance.md)
- [Back to OOP README](README.md)
