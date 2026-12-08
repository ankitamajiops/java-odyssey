# Instance and Static Members in Java

## 1. Introduction

In Java, class members are commonly classified as **instance members** and **static members**.

Class members include variables, methods, blocks, and nested classes.

The main difference is:

- **Instance members** belong to individual objects.
- **Static members** belong to the class itself and are shared at the class level.

Understanding this difference helps us decide whether data or behavior should be associated with each object or shared by all objects of a class.

## 2. What Are Instance Members?

Instance members are variables and methods that belong to individual objects of a class.

Each object gets its own copy of instance variables.

Instance methods are called using an object reference.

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
        Student s2 = new Student();

        s1.name = "Ankita";
        s1.age = 18;

        s2.name = "Rahul";
        s2.age = 20;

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

- `name` and `age` are instance variables.
- `display()` is an instance method.
- `s1` and `s2` are two different objects.
- Each object maintains its own values.

Changing the instance variables of one object does not automatically change those of another object.

## 3. What Are Static Members?

A **static member** belongs to the class rather than to individual objects.

The `static` keyword is used to declare static members.

Static members can be accessed using the class name without creating an object, subject to their access permissions.

### Syntax

```java
class ClassName {

    static dataType variableName;

    static returnType methodName() {

        // Method body
    }
}
```

Static members are useful when a value or operation is shared at the class level.

## 4. Static Variables

A static variable is also called a class variable.

Only one class-level copy of a static variable is maintained for the class, rather than a separate copy for every object.

### Example

```java
class Student {

    String name;

    static String college = "ITER";

    void display() {
        System.out.println(name + " - " + college);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();
        Student s2 = new Student();

        s1.name = "Ankita";
        s2.name = "Rahul";

        s1.display();
        s2.display();
    }
}
```

### Output

```text
Ankita - ITER
Rahul - ITER
```

### Explanation

- `name` is an instance variable.
- `college` is a static variable.
- Both objects share the same `college` variable.
- Each object has its own `name` variable.

We can access the static variable using the class name:

```java
System.out.println(Student.college);
```

This is generally preferred over accessing a static variable through an object reference.

## 5. Static Methods

A **static method** belongs to the class and can be called without creating an object.

It is declared using the `static` keyword.

### Example

```java
class Calculator {

    static int add(int a, int b) {

        return a + b;
    }
}

public class Main {

    public static void main(String[] args) {

        int result = Calculator.add(10, 20);

        System.out.println("Sum: " + result);
    }
}
```

### Output

```text
Sum: 30
```

### Explanation

- `add()` is a static method.
- It belongs to the `Calculator` class.
- We call it using `Calculator.add()`.
- No object is required.

## 6. Instance Methods vs Static Methods

| Instance Method | Static Method |
|---|---|
| Belongs to an object | Belongs to the class |
| Called using an object reference | Commonly called using the class name |
| Can directly access instance members | Cannot directly access instance members |
| Can access static members | Can access static members |
| Can use `this` | Cannot use `this` directly |

### Example

```java
class Student {

    String name = "Ankita";

    static String college = "ITER";

    void showName() {

        System.out.println(name);
        System.out.println(college);
    }

    static void showCollege() {

        System.out.println(college);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.showName();

        Student.showCollege();
    }
}
```

### Output

```text
Ankita
ITER
ITER
```

## 7. Difference Between Instance and Static Variables

| Instance Variable | Static Variable |
|---|---|
| Declared without `static` | Declared using `static` |
| Belongs to an object | Belongs to the class |
| Each object has its own copy | Shared at the class level |
| Created as part of each object | Initialized as part of class initialization |
| Accessed through an object reference | Commonly accessed using the class name |

## 8. Static Blocks

A **static block** is a block of code declared using the `static` keyword.

It is used to initialize static data or perform class-level initialization.

A static block is executed when the class is initialized, before its first active use.

### Example

```java
class Student {

    static String college;

    static {

        college = "ITER";

        System.out.println("Static block executed.");
    }
}

public class Main {

    public static void main(String[] args) {

        System.out.println(Student.college);
    }
}
```

### Output

```text
Static block executed.
ITER
```

### Explanation

1. The `Student` class is initialized.
2. Its static block executes.
3. The static variable `college` receives the value `"ITER"`.
4. The main method prints the value.

## 9. Static Members and Object Creation

Static members do not require object creation.

### Example

```java
class Counter {

    static int count = 0;

    Counter() {
        count++;
    }
}

public class Main {

    public static void main(String[] args) {

        new Counter();
        new Counter();
        new Counter();

        System.out.println("Objects created: " + Counter.count);
    }
}
```

### Output

```text
Objects created: 3
```

### Explanation

- `count` is shared by all objects of `Counter`.
- Every time the constructor executes, `count` increases.
- After creating three objects, the shared count becomes `3`.

## 10. Rules of Static Members

Important rules to remember:

1. Static variables belong to the class.
2. Static methods can be called without creating objects.
3. Static methods can directly access static members.
4. Static methods cannot directly access instance variables or instance methods.
5. Static methods cannot use `this` or `super` directly.
6. Instance methods can access both instance and static members.
7. Static blocks execute during class initialization.
8. Static members are commonly accessed using the class name.

## 11. Why Is the `main()` Method Static?

In Java, the main method is commonly written as:

```java
public static void main(String[] args)
```

The `static` keyword allows the JVM to invoke the main method without first creating an object of the class.

Here:

- `public`: Makes the method accessible to the JVM.
- `static`: Allows it to be called without creating an object.
- `void`: Indicates that it does not return a value.
- `main`: The conventional entry-point method name.
- `String[] args`: Receives command-line arguments.

## 12. Common Mistakes

### Mistake 1: Accessing an instance variable directly inside a static method

Incorrect:

```java
class Student {

    String name = "Ankita";

    static void display() {

        System.out.println(name);
    }
}
```

This causes a compilation error because `name` belongs to an object.

Correct:

```java
class Student {

    String name = "Ankita";

    static void display(Student s) {

        System.out.println(s.name);
    }
}
```

### Mistake 2: Thinking every object gets a separate static variable

Static variables are shared at the class level.

### Mistake 3: Using `this` inside a static method

Incorrect:

```java
static void display() {

    System.out.println(this);
}
```

A static method does not have a current object, so `this` cannot be used directly.

### Mistake 4: Calling a static method as if it required an object

Although Java permits accessing accessible static members through an object reference, using the class name is clearer and recommended.

Preferred:

```java
Student.showCollege();
```

## 13. Summary

- Instance members belong to individual objects.
- Static members belong to the class.
- Instance variables have separate values for different objects.
- Static variables are shared at the class level.
- Instance methods can access both instance and static members.
- Static methods can directly access static members but not instance members.
- Static blocks execute during class initialization.
- The `main()` method is static so the JVM can invoke it without creating an object.

---

**Previous Topic:** [The this Keyword](./04-this-Keyword.md)

**Next Topic:** [Encapsulation](./06-Encapsulation.md)

**Back to Section:** [09 - OOP](./README.md)
