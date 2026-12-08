# Introduction to Object-Oriented Programming (OOP)

## 1. What Is Object-Oriented Programming?

**Object-Oriented Programming (OOP)** is a programming approach that organizes a program using classes and objects.

It helps us write programs that are reusable, organized, modular, and easier to maintain.

Java is primarily an object-oriented programming language.

In OOP, we represent real-world entities as objects. Each object contains:

- **State:** The properties or data of an object.
- **Behavior:** The actions an object can perform.
- **Identity:** What distinguishes one object from another.

### Real-Life Example

Consider a car:

- State: Brand, color, speed.
- Behavior: Start, stop, accelerate.
- Identity: A particular car.

Similarly, in Java, we can represent a car using a class and create multiple car objects from it.

## 2. Why Do We Need OOP?

Before understanding OOP, let's look at some problems that can occur when programs become large.

In a procedural programming approach:

- Code may become difficult to organize as the program grows.
- Data and functions may be maintained separately.
- Reusing code across different parts of a program can become challenging.
- Changes in one part of a program may affect other parts.

OOP helps address these challenges by organizing related data and methods into classes and objects.

### Advantages of OOP

1. **Code Reusability:** Existing code can be reused through mechanisms such as inheritance.
2. **Modularity:** A large program can be divided into smaller classes.
3. **Data Protection:** Encapsulation helps control access to data.
4. **Maintainability:** Organized code is easier to understand and update.
5. **Flexibility:** Polymorphism allows different implementations through a common interface.
6. **Abstraction:** Unnecessary implementation details can be hidden.

## 3. Procedural Programming vs Object-Oriented Programming

| Procedural Programming | Object-Oriented Programming |
|---|---|
| Focuses on functions and procedures | Focuses on classes and objects |
| Data and functions are generally handled separately | Data and methods are organized into classes |
| Follows a function-oriented approach | Follows an object-oriented approach |
| Code reuse can be more difficult in large programs | Supports code reuse through inheritance and composition |
| Suitable for smaller, straightforward tasks | Useful for organizing complex applications |

### Example

Consider a student management system.

In procedural programming, separate functions may handle student details, marks, and attendance.

In OOP, we can create classes such as:

- `Student`
- `Marks`
- `Attendance`

Each class can contain the data and methods related to its responsibility.

## 4. Understanding Classes and Objects

Classes and objects are the basic building blocks of OOP.

### Class

A **class** is a blueprint or template used to create objects.

It defines the properties and behaviors that its objects can have.

Example:

```java
class Student {

    String name;
    int age;

    void study() {
        System.out.println("Student is studying.");
    }
}
```

Here:

- `Student` is the class.
- `name` and `age` are instance variables.
- `study()` is a method.

### Object

An **object** is an instance of a class.

It represents a specific entity with its own data.

Example:

```java
class Student {

    String name;

    void display() {
        System.out.println("Name: " + name);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.name = "Ankita";

        s1.display();
    }
}
```

### Output

```text
Name: Ankita
```

In this example, `s1` is a reference variable referring to a `Student` object.

## 5. Four Pillars of OOP

Object-Oriented Programming is commonly explained through four major principles:

1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

These principles help us design better object-oriented programs.

### 5.1 Encapsulation

**Encapsulation** is the process of combining data and the methods that operate on that data within a single unit called a class.

It also helps protect data by controlling how it can be accessed or modified.

Example:

```java
class BankAccount {

    private double balance;

    public void deposit(double amount) {

        if (amount > 0) {
            balance += amount;
        }
    }

    public double getBalance() {
        return balance;
    }
}
```

Here:

- `balance` is declared as `private`.
- It cannot be accessed directly from outside the class.
- The `deposit()` and `getBalance()` methods provide controlled access.

**Main benefit:** Data protection and controlled access.

### 5.2 Inheritance

**Inheritance** is a mechanism in which one class acquires accessible fields and methods from another class.

It promotes code reusability.

Example:

```java
class Animal {

    void eat() {
        System.out.println("Animal is eating.");
    }
}

class Dog extends Animal {

    void bark() {
        System.out.println("Dog is barking.");
    }
}

public class Main {

    public static void main(String[] args) {

        Dog d1 = new Dog();

        d1.eat();
        d1.bark();
    }
}
```

### Output

```text
Animal is eating.
Dog is barking.
```

Here:

- `Animal` is the parent class.
- `Dog` is the child class.
- `extends` is used to inherit from a class.

**Main benefit:** Code reusability.

### 5.3 Polymorphism

**Polymorphism** means one name or interface can represent different behaviors.

In Java, polymorphism is commonly achieved through method overloading and method overriding.

Example:

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}

public class Main {

    public static void main(String[] args) {

        Calculator c = new Calculator();

        System.out.println(c.add(10, 20));
        System.out.println(c.add(5.5, 4.5));
    }
}
```

### Output

```text
30
10.0
```

Here, the same method name `add()` performs operations with different parameter types.

**Main benefit:** Flexibility and multiple implementations.

### 5.4 Abstraction

**Abstraction** means hiding implementation details and showing only the essential functionality.

In Java, abstraction can be achieved using abstract classes and interfaces.

Example:

```java
abstract class Vehicle {

    abstract void start();
}

class Car extends Vehicle {

    void start() {
        System.out.println("Car starts with a button.");
    }
}

public class Main {

    public static void main(String[] args) {

        Car c = new Car();

        c.start();
    }
}
```

### Output

```text
Car starts with a button.
```

Here:

- `Vehicle` is an abstract class.
- `start()` is an abstract method.
- `Car` provides the implementation of `start()`.

**Main benefit:** Hides unnecessary implementation details.

## 6. Characteristics of OOP in Java

Some important characteristics of object-oriented programming in Java are:

1. **Classes and Objects:** Programs can be organized around objects created from classes.
2. **Encapsulation:** Data and related methods are combined within classes.
3. **Inheritance:** Classes can inherit from other classes.
4. **Polymorphism:** A common interface can represent different behaviors.
5. **Abstraction:** Implementation details can be hidden.
6. **Dynamic Binding:** Overridden instance methods can be selected at runtime based on the actual object.
7. **Message Passing:** Objects communicate by invoking methods on one another.

## 7. Real-World Applications of OOP

OOP is widely used in software development.

Some examples include:

| Application | Possible Classes |
|---|---|
| Banking System | BankAccount, Customer, Transaction |
| Student Management System | Student, Teacher, Course |
| E-commerce Application | Product, Customer, Order |
| Hospital Management System | Patient, Doctor, Appointment |
| Library Management System | Book, Member, Librarian |

Using classes and objects helps developers organize these applications into manageable components.

## 8. Common Mistakes

1. **Confusing classes and objects:** A class is a blueprint, while an object is an instance of that class.
2. **Thinking OOP means only using classes:** OOP also involves principles such as encapsulation, inheritance, polymorphism, and abstraction.
3. **Confusing encapsulation with abstraction:** Encapsulation focuses on combining data and methods and controlling access, while abstraction focuses on hiding implementation details.
4. **Assuming Java supports multiple inheritance through classes:** A Java class cannot directly extend multiple classes, although Java supports multiple inheritance of type through interfaces.
5. **Thinking inheritance should always be used for code reuse:** Composition is often a better choice when there is no genuine "is-a" relationship.

## 9. Summary

- OOP stands for Object-Oriented Programming.
- It organizes programs using classes and objects.
- A class is a blueprint, and an object is an instance of a class.
- OOP improves code organization, reusability, and maintainability.
- The four pillars of OOP are encapsulation, inheritance, polymorphism, and abstraction.
- Java supports important object-oriented features such as classes, objects, inheritance, interfaces, and method overriding.
- OOP is widely used to develop real-world applications.

---

**Next Topic:** [Class and Object in Java](./02-Class-and-Object.md)

**Back to Section:** [09 - OOP](./README.md)
