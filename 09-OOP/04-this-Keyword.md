# The `this` Keyword in Java

## 1. Introduction

The `this` keyword in Java is a reference variable that refers to the current object.

It is mainly used inside instance methods and constructors to refer to the current object's instance variables, methods, and constructors.

For example, when a local variable or constructor parameter has the same name as an instance variable, `this` helps distinguish between them.

## 2. Why Do We Use the `this` Keyword?

The `this` keyword is useful for:

1. Referring to the current object's instance variables.
2. Calling the current object's methods.
3. Calling another constructor of the same class.
4. Passing the current object as an argument.
5. Returning the current object from a method.

Let's understand each use with examples.

## 3. Referring to Current Object's Instance Variables

One of the most common uses of `this` is to distinguish instance variables from local variables or parameters having the same name.

### Example Without `this`

```java
class Student {

    String name;

    Student(String name) {
        name = name;
    }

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
Name: null
```

### Explanation

In the constructor:

```java
name = name;
```

Both occurrences of `name` refer to the constructor parameter because the parameter shadows the instance variable.

Therefore, the instance variable is not initialized with the supplied value.

### Correct Example Using `this`

```java
class Student {

    String name;

    Student(String name) {
        this.name = name;
    }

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

### Explanation

```java
this.name = name;
```

- `this.name` refers to the instance variable of the current object.
- `name` refers to the constructor parameter.

Therefore, the value passed to the constructor is assigned to the object's instance variable.

## 4. Calling Current Object's Methods

We can use `this` to call another instance method of the same object.

### Example

```java
class Student {

    void display() {
        System.out.println("Student details");
    }

    void show() {
        this.display();
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.show();
    }
}
```

### Output

```text
Student details
```

### Explanation

- `show()` is called using the object `s1`.
- Inside `show()`, `this.display()` calls the `display()` method on the same object.
- In this example, writing `display()` without `this` would also work.

## 5. Calling Another Constructor Using `this()`

The `this()` syntax is used to call another constructor of the same class.

This is known as **constructor chaining**.

### Example

```java
class Student {

    String name;
    int age;

    Student() {
        this("Unknown", 0);
    }

    Student(String name, int age) {

        this.name = name;
        this.age = age;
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
Name: Unknown
Age: 0
```

### Explanation

1. The no-argument constructor is called.
2. It uses `this("Unknown", 0)` to call the parameterized constructor.
3. The parameterized constructor initializes the instance variables.
4. The `display()` method prints the values.

### Important Rules

- `this()` must be the first statement in a constructor.
- It is used to call another constructor in the same class.
- A constructor cannot directly or indirectly call itself in a circular chain.
- `this()` and `super()` cannot both be used as the first constructor invocation in the same constructor.

## 6. Passing the Current Object as an Argument

We can pass `this` as an argument to another method.

This allows the current object to be used by another method.

### Example

```java
class Student {

    String name = "Ankita";

    void display() {
        System.out.println("Name: " + name);
    }

    void show(Student student) {
        student.display();
    }

    void send() {
        show(this);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.send();
    }
}
```

### Output

```text
Name: Ankita
```

### Explanation

- `send()` calls `show(this)`.
- `this` refers to the current `Student` object.
- The current object is passed to `show()`.
- `show()` calls the object's `display()` method.

## 7. Returning the Current Object

A method can return `this` to return the current object.

This technique is useful when designing methods that allow method chaining.

### Example

```java
class Student {

    String name;

    Student setName(String name) {

        this.name = name;

        return this;
    }

    void display() {
        System.out.println("Name: " + name);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.setName("Ankita").display();
    }
}
```

### Output

```text
Name: Ankita
```

### Explanation

- `setName()` assigns a value to the instance variable.
- `return this` returns the current object.
- We can immediately call `display()` on the returned object.

This is called **method chaining**.

## 8. Understanding `this` with Multiple Objects

The `this` keyword refers to the object whose instance method or constructor is currently executing.

### Example

```java
class Student {

    String name;

    Student(String name) {
        this.name = name;
    }

    void display() {
        System.out.println(this.name);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student("Ankita");
        Student s2 = new Student("Rahul");

        s1.display();
        s2.display();
    }
}
```

### Output

```text
Ankita
Rahul
```

### Explanation

- When `s1.display()` executes, `this` refers to the object referenced by `s1`.
- When `s2.display()` executes, `this` refers to the object referenced by `s2`.

Therefore, each object accesses its own instance variable.

## 9. Restrictions of the `this` Keyword

The `this` keyword has some important restrictions:

1. It cannot be used directly inside a static method because static methods are associated with the class rather than a particular object.
2. It cannot be used as a standalone reference in a static context.
3. `this()` can only be used to invoke another constructor of the same class.
4. `this()` must be the first statement in a constructor.

### Example: Invalid Use in a Static Method

```java
class Student {

    String name = "Ankita";

    static void display() {

        System.out.println(this.name);
    }
}
```

This produces a compilation error because `this` cannot be used in a static context.

## 10. `this` vs `this()`

These two expressions have different purposes.

| `this` | `this()` |
|---|---|
| Refers to the current object | Calls another constructor in the same class |
| Used to access instance members | Used for constructor chaining |
| Can be used in instance methods and constructors | Can only be used in a constructor |
| Does not need to be the first statement | Must be the first statement in a constructor |

## 11. Common Mistakes

### Mistake 1: Confusing `this` with `this()`

- `this` refers to the current object.
- `this()` calls another constructor in the same class.

### Mistake 2: Using `this` inside a static method

Incorrect:

```java
static void display() {
    System.out.println(this.name);
}
```

The `this` keyword cannot be used in a static context.

### Mistake 3: Forgetting the first-statement rule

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

### Mistake 4: Using `this` unnecessarily

Inside an instance method, if there is no naming conflict, we can access an instance variable directly.

Both statements are valid:

```java
System.out.println(name);
System.out.println(this.name);
```

Using `this` can still improve clarity.

## 12. Summary

- `this` is a reference to the current object.
- It helps distinguish instance variables from local variables and parameters.
- It can call methods of the current object.
- `this()` calls another constructor in the same class.
- `this` can be passed as an argument.
- A method can return `this` to support method chaining.
- `this` cannot be used directly in a static context.
- `this()` must be the first statement in a constructor.

---

**Previous Topic:** [Constructors in Java](./03-Constructors-in-Java.md)

**Next Topic:** [Instance and Static Members](./05-Instance-and-Static-Members.md)

**Back to Section:** [09 - OOP](./README.md)
