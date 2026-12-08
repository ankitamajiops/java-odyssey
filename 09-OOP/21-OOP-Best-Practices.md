# OOP Best Practices in Java

## 1. Introduction

Object-Oriented Programming (OOP) helps us write Java programs using classes and objects.

However, writing an OOP program is not just about using classes, inheritance, and polymorphism. It is also important to write code that is:

- Easy to understand.
- Easy to maintain.
- Reusable.
- Flexible.
- Well-organized.

**OOP best practices** are guidelines that help developers design better object-oriented programs.

## 2. Follow Encapsulation

Encapsulation means keeping data and the methods that operate on it together inside a class while controlling access to that data.

A good practice is to declare instance variables as `private` and provide controlled access through public methods when needed.

### Example

```java
class Student {
    private String name;
    private int marks;

    public void setName(String name) {
        this.name = name;
    }

    public void setMarks(int marks) {
        if (marks >= 0 && marks <= 100) {
            this.marks = marks;
        }
    }

    public String getName() {
        return name;
    }

    public int getMarks() {
        return marks;
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();

        s.setName("Ankita");
        s.setMarks(95);

        System.out.println("Name: " + s.getName());
        System.out.println("Marks: " + s.getMarks());
    }
}
```

Output:

```text
Name: Ankita
Marks: 95
```

**Why is this useful?**

- Prevents uncontrolled modification of data.
- Allows validation before updating values.
- Makes the class easier to maintain.

## 3. Follow the Single Responsibility Principle

The **Single Responsibility Principle (SRP)** states that a class should have one clear responsibility.

A class should not handle many unrelated tasks.

### Example of Poor Design

```java
class Student {
    void displayDetails() {
        System.out.println("Student details");
    }

    void calculateMarks() {
        System.out.println("Calculating marks");
    }

    void sendEmail() {
        System.out.println("Sending email");
    }
}
```

This class handles student details, calculations, and email operations.

### Improved Design

```java
class Student {
    void displayDetails() {
        System.out.println("Student details");
    }
}

class MarksCalculator {
    void calculateMarks() {
        System.out.println("Calculating marks");
    }
}

class EmailService {
    void sendEmail() {
        System.out.println("Sending email");
    }
}
```

Each class now has a more focused responsibility.

## 4. Prefer Composition Over Inheritance When Appropriate

Inheritance represents an **IS-A** relationship.

Composition represents a **HAS-A** relationship.

Use inheritance when a class is genuinely a specialized form of another class. Use composition when one object needs to use another object.

### Example

```java
class Engine {
    void start() {
        System.out.println("Engine started");
    }
}

class Car {
    private Engine engine = new Engine();

    void startCar() {
        engine.start();
        System.out.println("Car started");
    }
}

public class Main {
    public static void main(String[] args) {
        Car car = new Car();

        car.startCar();
    }
}
```

Output:

```text
Engine started
Car started
```

Here, a `Car` HAS-A `Engine`.

Composition can make classes more flexible because their components can be changed without creating a deep inheritance hierarchy.

## 5. Use Meaningful Class, Method, and Variable Names

Names should clearly describe their purpose.

### Poor Naming

```java
class A {
    int x;

    void m() {
        System.out.println(x);
    }
}
```

### Better Naming

```java
class Student {
    int totalMarks;

    void displayTotalMarks() {
        System.out.println(totalMarks);
    }
}
```

Follow Java naming conventions:

| Element | Naming Convention | Example |
|---|---|---|
| Class | PascalCase | `StudentDetails` |
| Method | camelCase | `calculateTotal()` |
| Variable | camelCase | `totalMarks` |
| Constant | UPPER_SNAKE_CASE | `MAX_MARKS` |
| Package | lowercase | `studentmanagement` |

Meaningful names make code easier to read and understand.

## 6. Keep Fields Private

Avoid making instance variables public unless there is a specific design reason.

### Poor Practice

```java
class BankAccount {
    public double balance;
}
```

Any accessible code can directly change the balance.

### Better Practice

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

This allows the class to control how its balance changes.

For real financial applications, monetary values should generally use `BigDecimal` rather than `double`.

## 7. Avoid Unnecessary Inheritance

Do not use inheritance just to reuse a few lines of code.

Inheritance should represent a meaningful IS-A relationship.

For example:

- A `Dog` IS-A `Animal`.
- A `Car` IS-A `Vehicle`.
- A `Student` IS-A `Person`.

A `Car` is not an `Engine`. Therefore, composition is more appropriate for connecting these two classes.

Unnecessary inheritance can make programs difficult to understand and maintain.

## 8. Use Polymorphism

Polymorphism allows a common parent type or interface to represent different implementations.

It helps reduce tightly coupled code.

### Example

```java
interface Payment {
    void pay();
}

class UpiPayment implements Payment {
    public void pay() {
        System.out.println("Payment through UPI");
    }
}

class CardPayment implements Payment {
    public void pay() {
        System.out.println("Payment through Card");
    }
}

public class Main {
    public static void main(String[] args) {
        Payment payment;

        payment = new UpiPayment();
        payment.pay();

        payment = new CardPayment();
        payment.pay();
    }
}
```

Output:

```text
Payment through UPI
Payment through Card
```

The same interface can represent different payment implementations.

## 9. Use Interfaces for Abstraction

Interfaces define a contract that implementing classes agree to follow.

They are useful when different classes should provide the same operations in their own way.

### Example

```java
interface Printable {
    void print();
}

class Document implements Printable {
    public void print() {
        System.out.println("Printing document");
    }
}

class Image implements Printable {
    public void print() {
        System.out.println("Printing image");
    }
}

public class Main {
    public static void main(String[] args) {
        Printable p1 = new Document();
        Printable p2 = new Image();

        p1.print();
        p2.print();
    }
}
```

Output:

```text
Printing document
Printing image
```

Using interfaces helps create flexible and loosely coupled programs.

## 10. Keep Methods Small and Focused

A method should generally perform one clear task.

Avoid writing very long methods that handle many unrelated operations.

### Example

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    int multiply(int a, int b) {
        return a * b;
    }

    void displayResult(int result) {
        System.out.println("Result: " + result);
    }
}
```

Each method has a specific purpose.

Benefits:

- Easier debugging.
- Better readability.
- Easier testing.
- Greater reusability.

## 11. Use Constructors to Initialize Objects

Constructors should initialize objects into a valid state.

### Example

```java
class Student {
    private String name;
    private int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    void display() {
        System.out.println(name + " - " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student("Ankita", 18);

        s.display();
    }
}
```

Output:

```text
Ankita - 18
```

Initializing important fields through constructors can prevent objects from being created with incomplete data.

## 12. Use the `final` Keyword When Appropriate

The `final` keyword can help prevent unwanted changes.

It can be applied to variables, methods, and classes.

### A. Final Variable

```java
final int MAX_MARKS = 100;
```

Its value cannot be reassigned after initialization.

### B. Final Method

```java
class Parent {
    final void display() {
        System.out.println("Cannot be overridden");
    }
}
```

A subclass cannot override this method.

### C. Final Class

```java
final class Security {
}
```

A final class cannot be extended.

Use `final` when the design requires these restrictions, not automatically everywhere.

## 13. Follow the DRY Principle

DRY stands for **Don't Repeat Yourself**.

It means avoiding unnecessary duplication of code.

### Poor Practice

```java
public class Main {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        System.out.println(a + b);

        int x = 30;
        int y = 40;
        System.out.println(x + y);
    }
}
```

### Better Practice

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator c = new Calculator();

        System.out.println(c.add(10, 20));
        System.out.println(c.add(30, 40));
    }
}
```

Output:

```text
30
70
```

The `add()` method can be reused instead of repeating the same logic.

## 14. Use Comments and Documentation Properly

Comments should explain important logic, decisions, or non-obvious behavior.

Avoid comments that simply repeat what the code already says.

### Unnecessary Comment

```java
// Add two numbers
int sum = a + b;
```

### More Useful Comment

```java
// Ignore negative values because marks cannot be negative.
if (marks >= 0) {
    totalMarks += marks;
}
```

For public APIs and important methods, JavaDoc comments can describe their purpose and parameters.

## 15. Handle Exceptions Properly

Do not ignore exceptions or use empty catch blocks.

### Poor Practice

```java
try {
    int result = 10 / 0;
} catch (Exception e) {
}
```

The exception is silently ignored.

### Better Practice

```java
public class Main {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;
            System.out.println(result);
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero.");
        }
    }
}
```

Output:

```text
Cannot divide by zero.
```

Handle exceptions that your program can reasonably recover from, and provide useful information when something goes wrong.

## 16. Write Testable Code

A good OOP design makes it easier to test individual classes and methods.

For example:

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }
}
```

This method can be tested independently:

```java
public class Main {
    public static void main(String[] args) {
        Calculator c = new Calculator();

        if (c.add(10, 20) == 30) {
            System.out.println("Test passed");
        } else {
            System.out.println("Test failed");
        }
    }
}
```

Output:

```text
Test passed
```

For larger projects, use a testing framework such as JUnit.

## 17. Important OOP Design Principles

Some widely used design principles help developers create maintainable object-oriented software.

| Principle | Meaning |
|---|---|
| SRP | Single Responsibility Principle |
| OCP | Open/Closed Principle |
| LSP | Liskov Substitution Principle |
| ISP | Interface Segregation Principle |
| DIP | Dependency Inversion Principle |

Together, these five principles are known as **SOLID principles**.

They help guide class design, inheritance, interfaces, and dependencies. They will be explored in more detail when studying software design.

## 18. Summary

- Follow encapsulation by protecting internal data.
- Give each class a clear responsibility.
- Prefer composition when an IS-A relationship does not exist.
- Use meaningful names for classes, methods, and variables.
- Keep fields private whenever possible.
- Avoid unnecessary inheritance.
- Use polymorphism and interfaces to create flexible designs.
- Keep methods small and focused.
- Initialize objects properly using constructors.
- Use `final` when appropriate.
- Avoid duplicate code by following DRY.
- Write useful comments and handle exceptions properly.
- Design code so that it can be tested easily.
- Understand SOLID principles for better object-oriented design.

## 19. Previous and Next Topics

**Previous Topic:** [Packages and Access Modifiers](20-Packages-and-Access-Modifiers.md)

**Back to:** [OOP README](README.md)
