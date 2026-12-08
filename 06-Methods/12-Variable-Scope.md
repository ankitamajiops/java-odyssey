# Variable Scope in Java

## 1. Introduction

Variable scope refers to the region of a program where a variable can be accessed or used.

In Java, variables are declared in different places, and their accessibility depends on where they are declared.

Understanding variable scope helps us write organized programs and avoid errors.

The main types of variable scope are:

1. Local variable scope.
2. Instance variable scope.
3. Static variable scope.
4. Block scope.

## 2. Local Variables

A local variable is declared inside a method, constructor, or block.

It can only be accessed within the region where it is declared.

### Example

```java
public class Main {

    public static void main(String[] args) {
        int number = 10;

        System.out.println(number);
    }
}
```

**Output:**

```text
10
```

**Explanation:**

- `number` is a local variable.
- It is declared inside the `main()` method.
- It can be accessed within the scope of `main()`.

### Example: Local Variable Cannot Be Accessed Outside Its Method

```java
public class Main {

    static void display() {
        int number = 20;
    }

    public static void main(String[] args) {
        // System.out.println(number); // Compilation error
    }
}
```

The variable `number` belongs to the `display()` method and cannot be accessed directly from `main()`.

## 3. Instance Variables

An instance variable is declared inside a class but outside all methods, constructors, and blocks.

It belongs to an individual object.

### Example

```java
public class Student {

    int age = 18;

    void display() {
        System.out.println(age);
    }

    public static void main(String[] args) {
        Student obj = new Student();

        obj.display();
    }
}
```

**Output:**

```text
18
```

**Explanation:**

- `age` is an instance variable.
- It is declared inside the class but outside the method.
- It can be accessed directly by instance methods of the same object.
- Each object gets its own copy of the instance variable.

## 4. Static Variables

A static variable is declared inside a class using the `static` keyword, outside methods, constructors, and blocks.

It belongs to the class rather than individual objects.

### Example

```java
public class Student {

    static String college = "ITER";

    void display() {
        System.out.println(college);
    }

    public static void main(String[] args) {
        Student obj = new Student();

        obj.display();
        System.out.println(Student.college);
    }
}
```

**Output:**

```text
ITER
ITER
```

**Explanation:**

- `college` is a static variable.
- It belongs to the `Student` class.
- It can be accessed using the class name.
- It is shared among instances of the class.

## 5. Block Scope

A block is a group of statements enclosed within curly braces `{ }`.

A variable declared inside a block can only be accessed within that block and its nested blocks.

### Example

```java
public class Main {

    public static void main(String[] args) {

        if (true) {
            int number = 50;

            System.out.println(number);
        }

        // System.out.println(number); // Compilation error
    }
}
```

**Output:**

```text
50
```

**Explanation:**

- `number` is declared inside the `if` block.
- It can be accessed inside that block.
- It cannot be accessed outside the block.

## 6. Variable Scope in Loops

Variables declared inside a loop are generally limited to that loop's scope.

### Example

```java
public class Main {

    public static void main(String[] args) {

        for (int i = 1; i <= 3; i++) {
            System.out.println(i);
        }

        // System.out.println(i); // Compilation error
    }
}
```

**Output:**

```text
1
2
3
```

The variable `i` is declared in the `for` loop initialization and cannot be accessed after the loop.

## 7. Variable Shadowing

Variable shadowing occurs when a variable declared in an inner scope has the same name as a variable in an outer scope.

The inner variable temporarily hides the outer variable within its scope.

### Example

```java
public class Main {

    static int number = 10;

    public static void main(String[] args) {

        int number = 20;

        System.out.println(number);
        System.out.println(Main.number);
    }
}
```

**Output:**

```text
20
10
```

**Explanation:**

- The class-level static variable has the value `10`.
- The local variable has the value `20`.
- The local variable shadows the static variable inside `main()`.
- `Main.number` accesses the static variable explicitly.

## 8. Difference Between Different Variables

| Variable Type | Declaration Location | Accessibility |
|---|---|---|
| Local variable | Inside a method or constructor | Within its declared scope |
| Instance variable | Inside a class, outside methods | Through an object; directly within instance members |
| Static variable | Inside a class using `static` | Through the class or an object |
| Block variable | Inside a block `{ }` | Within that block and nested scopes |

## 9. Important Rules

1. Local variables must be initialized before they are used.
2. Instance variables receive default values if not explicitly initialized.
3. Static variables also receive default values if not explicitly initialized.
4. A variable declared inside a block cannot be accessed outside that block.
5. Local variables cannot be declared again with the same name in an overlapping local scope.
6. An inner scope may declare a variable with the same name as an outer class-level variable, thereby shadowing it.
7. Static methods cannot directly access instance variables without an object reference.

## 10. Common Mistakes

### Mistake 1: Using a local variable outside its scope

Incorrect:

```java
public class Main {

    public static void main(String[] args) {

        if (true) {
            int number = 10;
        }

        // System.out.println(number); // Compilation error
    }
}
```

Correct:

```java
public class Main {

    public static void main(String[] args) {

        int number = 10;

        if (true) {
            System.out.println(number);
        }
    }
}
```

### Mistake 2: Using a local variable without initialization

Incorrect:

```java
int number;
System.out.println(number);
```

Correct:

```java
int number = 10;
System.out.println(number);
```

Local variables do not automatically receive default values.

## 11. Summary

Variable scope determines where a variable can be accessed in a Java program.

Local variables belong to methods or blocks, instance variables belong to objects, and static variables belong to classes.

Understanding scope helps prevent compilation errors and makes programs easier to maintain.

---

**Previous Topic:** [Method Overloading and Type Promotion](11-Method-Overloading-and-Type-Promotion.md)

**Next Topic:** [Pass-by-Value in Java](13-Pass-by-Value-in-Java.md)
