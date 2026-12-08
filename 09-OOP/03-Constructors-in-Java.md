# Constructors in Java

## 1. Introduction

A **constructor** in Java is a special member of a class that is used to initialize objects.

It is automatically called when an object is created using the `new` keyword.

Constructors help assign initial values to an object's instance variables.

For example, when creating a student object, we may want to initialize its name, age, and registration number immediately.

## 2. What Is a Constructor?

A constructor is a special block of code that:

- Has the same name as the class.
- Does not have a return type, not even `void`.
- Is called automatically when an object is created.
- Is commonly used to initialize instance variables.

### Syntax

```java
class ClassName {

    // Constructor
    ClassName() {

        // Initialization code
    }
}
```

### Example

```java
class Student {

    String name;
    int age;

    Student() {
        name = "Ankita";
        age = 18;
    }

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.display();
    }
}
```

### Output

```text
Name: Ankita
Age: 18
```

### Explanation

1. `Student()` is the constructor.
2. It has the same name as the class.
3. When `new Student()` executes, the constructor is called automatically.
4. The constructor initializes `name` and `age`.
5. The `display()` method prints the initialized values.

## 3. Types of Constructors in Java

Java constructors are commonly classified into:

1. Default constructor provided by the compiler.
2. No-argument constructor written by the programmer.
3. Parameterized constructor.

Let's understand each one.

## 4. Default Constructor

A **default constructor** is automatically provided by the Java compiler if a class does not contain any constructor.

It initializes instance variables with their default values.

### Example

```java
class Student {

    String name;
    int age;

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.display();
    }
}
```

### Output

```text
Name: null
Age: 0
```

### Explanation

- We did not write any constructor in the `Student` class.
- The compiler provides a default constructor.
- The instance variables receive their default values.
- `name` receives `null`.
- `age` receives `0`.

**Important:** The compiler provides a default constructor only when no constructor is declared in the class.

If we write even one constructor ourselves, the compiler does not automatically provide the default constructor.

## 5. No-Argument Constructor

A **no-argument constructor** is a constructor written by the programmer that does not accept any parameters.

It can initialize objects with predefined values.

### Example

```java
class Student {

    String name;
    int age;

    Student() {
        name = "Rahul";
        age = 20;
    }

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.display();
    }
}
```

### Output

```text
Name: Rahul
Age: 20
```

### Explanation

- `Student()` is a programmer-defined no-argument constructor.
- It does not accept any parameters.
- It initializes the object's variables with predefined values.

### Default Constructor vs No-Argument Constructor

| Default Constructor | No-Argument Constructor |
|---|---|
| Provided automatically by the compiler | Written explicitly by the programmer |
| Added only when no constructor is declared | Can be written even when other constructors exist |
| Initializes fields with default values | Can initialize fields with custom values |

## 6. Parameterized Constructor

A **parameterized constructor** is a constructor that accepts parameters.

It allows us to initialize different objects with different values.

### Syntax

```java
class ClassName {

    ClassName(dataType parameter1, dataType parameter2) {

        // Initialization
    }
}
```

### Example

```java
class Student {

    String name;
    int age;

    Student(String studentName, int studentAge) {

        name = studentName;
        age = studentAge;
    }

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student("Ankita", 18);
        Student s2 = new Student("Rahul", 20);

        s1.display();

        System.out.println();

        s2.display();
    }
}
```

### Output

```text
Name: Ankita
Age: 18

Name: Rahul
Age: 20
```

### Explanation

- The constructor accepts two parameters.
- The first parameter initializes the student's name.
- The second parameter initializes the student's age.
- Different values can be passed while creating different objects.

This makes object initialization more flexible.

## 7. Constructor Overloading

**Constructor overloading** means defining multiple constructors in the same class with different parameter lists.

The constructors must differ in their number, types, or order of parameters.

### Example

```java
class Student {

    String name;
    int age;

    Student() {
        name = "Unknown";
        age = 0;
    }

    Student(String studentName) {
        name = studentName;
        age = 18;
    }

    Student(String studentName, int studentAge) {
        name = studentName;
        age = studentAge;
    }

    void display() {
        System.out.println(name + " - " + age);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();
        Student s2 = new Student("Ankita");
        Student s3 = new Student("Rahul", 20);

        s1.display();
        s2.display();
        s3.display();
    }
}
```

### Output

```text
Unknown - 0
Ankita - 18
Rahul - 20
```

### Explanation

The `Student` class contains three constructors:

1. `Student()` – accepts no arguments.
2. `Student(String studentName)` – accepts one argument.
3. `Student(String studentName, int studentAge)` – accepts two arguments.

Java selects the appropriate constructor based on the arguments supplied when creating the object.

## 8. Constructor vs Method

Constructors and methods may look similar, but they have different purposes.

| Constructor | Method |
|---|---|
| Initializes an object | Performs an operation |
| Name must match the class name | Can have any valid method name |
| Has no return type | Has a return type or `void` |
| Called automatically during object creation | Usually called explicitly |
| Cannot be inherited or overridden | Methods can be inherited and overridden, subject to Java rules |

### Example

```java
class Student {

    String name;

    // Constructor
    Student(String studentName) {
        name = studentName;
    }

    // Method
    void display() {
        System.out.println("Name: " + name);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student("Ankita");

        s1.display();
    }
}
```

### Output

```text
Name: Ankita
```

Here, `Student()` initializes the object, while `display()` performs an operation.

## 9. Constructor Chaining

**Constructor chaining** means calling one constructor from another constructor.

In Java, we can use `this()` to call another constructor of the same class.

### Example

```java
class Student {

    String name;
    int age;

    Student() {
        this("Unknown", 0);
    }

    Student(String studentName, int studentAge) {
        name = studentName;
        age = studentAge;
    }

    void display() {
        System.out.println(name + " - " + age);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.display();
    }
}
```

### Output

```text
Unknown - 0
```

### Explanation

- The no-argument constructor calls the parameterized constructor.
- `this("Unknown", 0)` passes values to the other constructor.
- The parameterized constructor initializes the instance variables.

**Important rules:**

- `this()` must be the first statement in a constructor.
- A constructor cannot call itself directly or indirectly in a circular chain.
- `this()` is used to call another constructor in the same class.

We will study the `this` keyword in detail in the next topic.

## 10. Important Rules of Constructors

1. A constructor must have the same name as its class.
2. A constructor does not have a return type.
3. Constructors are called during object creation.
4. Constructors can be overloaded.
5. Constructors cannot be inherited.
6. Constructors cannot be overridden.
7. Constructors can have access modifiers such as `public`, `protected`, and `private`.
8. If no constructor is declared, the compiler provides a default constructor.
9. If a programmer declares a constructor, the compiler does not automatically provide a default constructor.
10. A constructor can call another constructor using `this()`.

## 11. Common Mistakes

### Mistake 1: Giving a constructor a return type

Incorrect:

```java
void Student() {
    System.out.println("Constructor");
}
```

This is a method, not a constructor, because it has the `void` return type.

Correct:

```java
Student() {
    System.out.println("Constructor");
}
```

### Mistake 2: Using a different name

Incorrect:

```java
class Student {

    Teacher() {
        System.out.println("Hello");
    }
}
```

The constructor name must match the class name.

### Mistake 3: Assuming the default constructor always exists

If a programmer defines a parameterized constructor, Java does not automatically add a no-argument constructor.

For example:

```java
class Student {

    Student(String name) {
        System.out.println(name);
    }
}
```

This statement will cause a compilation error:

```java
Student s1 = new Student();
```

There is no no-argument constructor available.

### Mistake 4: Forgetting the first-statement rule of `this()`

Incorrect:

```java
Student() {
    System.out.println("Hello");
    this("Ankita");
}
```

Correct:

```java
Student() {
    this("Ankita");
    System.out.println("Hello");
}
```

## 12. Summary

- A constructor is a special member used to initialize objects.
- Its name must match the class name.
- It does not have a return type.
- It is called automatically during object creation.
- The compiler provides a default constructor when no constructor is declared.
- A no-argument constructor is explicitly written without parameters.
- A parameterized constructor accepts values during object creation.
- Constructor overloading allows multiple constructors in one class.
- Constructor chaining allows one constructor to call another.
- The `this()` keyword is used to call another constructor in the same class.

---

**Previous Topic:** [Class and Object in Java](./02-Class-and-Object.md)

**Next Topic:** [The this Keyword](./04-this-Keyword.md)

**Back to Section:** [09 - OOP](./README.md)
