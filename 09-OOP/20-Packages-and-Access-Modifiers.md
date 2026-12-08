# Packages and Access Modifiers in Java

## 1. Introduction

Java provides **packages** and **access modifiers** to organize code and control access to classes, methods, constructors, and variables.

- **Packages** help organize related classes and interfaces.
- **Access modifiers** control where members of a class can be accessed.

These concepts help make Java applications organized, secure, reusable, and easier to maintain.

## 2. What Is a Package?

A **package** in Java is a group of related classes, interfaces, and subpackages.

Think of a package as a folder that organizes Java files.

For example:

```text
com
 └── example
      ├── Student.java
      ├── Teacher.java
      └── Main.java
```

Here, `Student`, `Teacher`, and `Main` can belong to the same package.

### Why Are Packages Used?

1. To organize related classes.
2. To avoid naming conflicts between classes.
3. To improve code reusability.
4. To make large projects easier to maintain.
5. To control access to classes and members.

## 3. Types of Packages

Java packages can be broadly divided into two categories.

### A. Built-in Packages

These packages are provided by Java.

Examples:

| Package | Purpose |
|---|---|
| `java.lang` | Basic language classes |
| `java.util` | Utility classes such as Scanner and ArrayList |
| `java.io` | Input and output operations |
| `java.net` | Networking |
| `java.time` | Date and time operations |

Example:

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter your name: ");
        String name = sc.nextLine();

        System.out.println("Hello, " + name);

        sc.close();
    }
}
```

Output:

```text
Enter your name: Ankita
Hello, Ankita
```

### B. User-Defined Packages

These are packages created by programmers to organize their own classes.

Example:

```java
package mypackage;

public class Student {
    public void display() {
        System.out.println("Student class");
    }
}
```

The package declaration tells Java that this class belongs to `mypackage`.

**Important:** The package declaration must be the first non-comment statement in a Java source file.

## 4. How to Create and Use a Package

Let's create a simple package containing a `Student` class and use it from another class.

### Step 1: Create the package class

File: `mypackage/Student.java`

```java
package mypackage;

public class Student {
    public void display() {
        System.out.println("Welcome to Java Packages!");
    }
}
```

### Step 2: Create the main class

File: `Main.java`

```java
import mypackage.Student;

public class Main {
    public static void main(String[] args) {
        Student s = new Student();

        s.display();
    }
}
```

### Step 3: Compile the program

Open the terminal in the directory containing `Main.java` and the `mypackage` folder.

Run:

```bash
javac -d . mypackage/Student.java Main.java
```

The `-d .` option tells the compiler to place generated class files in the current directory, following the package structure.

### Step 4: Run the program

```bash
java Main
```

Output:

```text
Welcome to Java Packages!
```

## 5. Importing Packages

The `import` keyword allows us to use classes from another package without writing their fully qualified names every time.

### A. Import a Specific Class

```java
import java.util.Scanner;
```

This imports only the `Scanner` class.

### B. Import All Accessible Types in a Package

```java
import java.util.*;
```

This allows us to refer to accessible types declared directly in `java.util` without writing their fully qualified names.

**Note:** A wildcard import does not import classes from subpackages.

### C. Use a Fully Qualified Name

We can use a class without an import statement by writing its complete package name.

```java
public class Main {
    public static void main(String[] args) {
        java.util.Scanner sc = new java.util.Scanner(System.in);

        System.out.print("Enter a number: ");
        int number = sc.nextInt();

        System.out.println("Number: " + number);

        sc.close();
    }
}
```

## 6. What Are Access Modifiers?

**Access modifiers** are keywords that define the visibility and accessibility of classes, methods, constructors, and variables.

Java provides four access levels:

1. `public`
2. `protected`
3. Default (package-private)
4. `private`

## 7. Types of Access Modifiers

### A. Public

The `public` modifier allows a member to be accessed from any class, provided the class itself is accessible.

Example:

```java
class Student {
    public String name = "Ankita";

    public void display() {
        System.out.println(name);
    }
}
```

The public member can be accessed from another class if the containing class is accessible.

### B. Private

The `private` modifier allows a member to be accessed only within the class in which it is declared.

Example:

```java
class Student {
    private int marks = 95;

    public void display() {
        System.out.println("Marks: " + marks);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();

        s.display();

        // System.out.println(s.marks);
        // This causes a compilation error.
    }
}
```

Output:

```text
Marks: 95
```

The `marks` variable cannot be accessed directly from `Main` because it is private.

### C. Default (Package-Private)

When no access modifier is specified, Java uses **default access**, also called package-private access.

The member can be accessed by classes in the same package, but not by unrelated classes in other packages.

Example:

```java
class Student {
    int marks = 90;

    void display() {
        System.out.println("Marks: " + marks);
    }
}
```

Here, both `marks` and `display()` have package-private access.

### D. Protected

The `protected` modifier allows access:

- Within the same package.
- In subclasses located in other packages, subject to Java's protected-access rules.

Example:

```java
class Parent {
    protected void display() {
        System.out.println("Protected method");
    }
}

class Child extends Parent {
    public void show() {
        display();
    }
}
```

Output when `Child.show()` is called:

```text
Protected method
```

A subclass in another package can access a protected inherited member through the subclass inheritance rules. It cannot freely access that member through an arbitrary parent-class object.

## 8. Difference Between Access Modifiers

The following table shows the accessibility of class members.

| Access modifier | Same class | Same package | Subclass in another package | Unrelated class in another package |
|---|---|---|---|---|
| `public` | Yes | Yes | Yes | Yes |
| `protected` | Yes | Yes | Yes, subject to subclass rules | No |
| Default | Yes | Yes | No | No |
| `private` | Yes | No | No | No |

Remember:

- `public` provides the widest access.
- `private` provides the most restricted access.
- Default access is limited to the same package.
- `protected` supports package access and controlled subclass access.

## 9. Access Modifiers for Classes

For top-level classes, Java allows only two access levels:

- `public`
- Default (package-private)

Example:

```java
public class Student {
}
```

A package-private top-level class:

```java
class Teacher {
}
```

A top-level class cannot be declared `private` or `protected`.

However, nested classes can use all four access modifiers.

## 10. Packages and Access Modifiers Together

Packages and access modifiers work together to organize code and control visibility.

Consider this structure:

```text
Project
│
├── Main.java
│
└── mypackage
    └── Student.java
```

**Student.java**

```java
package mypackage;

public class Student {
    public String name = "Ankita";

    private int marks = 95;

    public void display() {
        System.out.println("Name: " + name);
        System.out.println("Marks: " + marks);
    }
}
```

**Main.java**

```java
import mypackage.Student;

public class Main {
    public static void main(String[] args) {
        Student s = new Student();

        System.out.println(s.name);

        s.display();

        // System.out.println(s.marks);
        // Private member cannot be accessed directly.
    }
}
```

Output:

```text
Ankita
Name: Ankita
Marks: 95
```

The `Student` class is public, so it can be imported and used from another package. Its `marks` variable remains private.

## 11. Common Mistakes

### Mistake 1: Placing the package declaration in the wrong position

Incorrect:

```java
import java.util.Scanner;

package mypackage;
```

Correct:

```java
package mypackage;

import java.util.Scanner;
```

### Mistake 2: Accessing a private variable directly

Incorrect:

```java
class Student {
    private int marks = 90;
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();

        System.out.println(s.marks);
    }
}
```

This causes a compilation error because `marks` is private.

### Mistake 3: Assuming default access means public

Default access is not public. It is restricted to the same package.

### Mistake 4: Assuming wildcard imports include subpackages

```java
import java.util.*;
```

This does not import classes from `java.util.concurrent`.

### Mistake 5: Forgetting the package folder structure

A class declared in `package mypackage;` should normally be stored in a matching `mypackage` directory.

## 12. Best Practices

1. Use meaningful package names.
2. Keep related classes in the same package.
3. Use `private` for internal fields whenever possible.
4. Provide public methods when controlled access is needed.
5. Avoid making every variable public.
6. Use `protected` only when inheritance-based access is required.
7. Follow Java naming conventions for packages and classes.
8. Keep package declarations consistent with the directory structure.

## 13. Summary

- A package is used to organize related Java classes and interfaces.
- Java provides built-in and user-defined packages.
- The `package` keyword declares a class's package.
- The `import` keyword makes types easier to refer to.
- Access modifiers control the visibility of classes and members.
- Java provides `public`, `protected`, default, and `private` access levels.
- Top-level classes can only be public or package-private.
- Packages and access modifiers help build organized and maintainable applications.

## 14. Previous and Next Topics

**Previous Topic:** [Object Class and Its Methods](19-Object-Class-and-Its-Methods.md)

**Next Topic:** [OOP Best Practices](21-OOP-Best-Practices.md)

**Back to:** [OOP README](README.md)
