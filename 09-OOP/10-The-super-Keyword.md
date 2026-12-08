# The `super` Keyword in Java

## 1. Introduction

In Java, the **`super` keyword** is a reference keyword used to refer to the immediate parent class object.

It is mainly used in inheritance when a child class needs to access members of its parent class.

The `super` keyword is commonly used for three purposes:

1. Accessing parent class variables.
2. Calling parent class methods.
3. Calling parent class constructors.

---

## 2. Why Do We Need the `super` Keyword?

Consider a parent class and a child class that both have a variable with the same name.

Without `super`, accessing that variable inside the child class refers to the child class's own variable.

The `super` keyword allows us to access the parent class variable.

Similarly, it allows us to call a parent class method or constructor explicitly.

---

## 3. Using `super` to Access Parent Class Variables

When both parent and child classes have variables with the same name, `super` can be used to access the parent class variable.

### Example

```java
class Parent {

    int number = 10;
}

class Child extends Parent {

    int number = 20;

    void display() {

        System.out.println("Child number: " + number);
        System.out.println("Parent number: " + super.number);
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
Child number: 20
Parent number: 10
```

### Explanation

- `number` refers to the variable declared in the child class.
- `super.number` refers to the variable declared in the immediate parent class.
- Both variables have the same name, but `super` distinguishes them.

**Important:** `super` accesses the immediate parent class's member, not an arbitrary ancestor's member directly.

---

## 4. Using `super` to Call Parent Class Methods

A child class can override an inherited method.

If we want to call the original implementation from the parent class, we can use `super`.

### Example

```java
class Animal {

    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {

        super.sound();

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
Animal makes a sound
Dog barks
```

### Explanation

- `Animal` defines the `sound()` method.
- `Dog` overrides the same method.
- `super.sound()` calls the parent class implementation.
- The next statement prints the child class's additional behavior.

This is useful when we want to extend the functionality of a parent method rather than completely replace it.

---

## 5. Using `super()` to Call Parent Class Constructors

The `super()` constructor call is used to invoke a constructor of the immediate parent class.

It is useful when the parent class requires initialization before the child class is initialized.

### Example

```java
class Parent {

    Parent() {
        System.out.println("Parent constructor");
    }
}

class Child extends Parent {

    Child() {

        super();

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

- `super()` calls the parent class's no-argument constructor.
- The parent constructor executes first.
- The child constructor executes afterward.

When a constructor does not explicitly call `this()` or `super()`, Java inserts an implicit no-argument `super()` call when the parent has an accessible no-argument constructor.

---

## 6. Calling a Parameterized Parent Constructor

We can also use `super(arguments)` to call a parameterized constructor of the parent class.

### Example

```java
class Person {

    String name;
    int age;

    Person(String name, int age) {

        this.name = name;
        this.age = age;
    }
}

class Student extends Person {

    int rollNumber;

    Student(String name, int age, int rollNumber) {

        super(name, age);

        this.rollNumber = rollNumber;
    }

    void display() {

        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Roll Number: " + rollNumber);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student("Ankita", 19, 101);

        s.display();
    }
}
```

**Output:**

```text
Name: Ankita
Age: 19
Roll Number: 101
```

### Explanation

- `Person` is the parent class.
- `Student` is the child class.
- The parent constructor initializes `name` and `age`.
- `super(name, age)` passes the required arguments to the parent constructor.
- The child constructor initializes `rollNumber`.

This avoids repeating the parent class initialization code.

---

## 7. Difference Between `this` and `super`

Both `this` and `super` are reference keywords, but they refer to different parts of an object.

| `this` | `super` |
|---|---|
| Refers to the current object | Refers to the immediate parent class part of the current object |
| Accesses current class members | Accesses accessible parent class members |
| Calls another constructor in the same class using `this()` | Calls a parent constructor using `super()` |
| Can call current class methods | Can call parent class methods |

### Example

```java
class Parent {

    int number = 10;
}

class Child extends Parent {

    int number = 20;

    void display() {

        System.out.println(this.number);
        System.out.println(super.number);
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
20
10
```

Here:

- `this.number` accesses the child class variable.
- `super.number` accesses the parent class variable.

---

## 8. Important Rules of the `super` Keyword

1. `super` is used in the context of inheritance.
2. It refers to the immediate parent class.
3. It can access accessible parent class variables.
4. It can call accessible parent class methods.
5. `super()` calls a parent class constructor.
6. `super()` must be the first statement in a constructor.
7. `super()` and `this()` cannot both be used as explicit constructor calls in the same constructor.
8. A constructor cannot use `super()` inside a static method.
9. Private parent class members cannot be accessed directly using `super`.

---

## 9. Common Mistakes

### Mistake 1: Writing `super()` After Another Statement

Incorrect:

```java
class Child extends Parent {

    Child() {

        System.out.println("Child constructor");

        // Invalid: super() must be first
        // super();
    }
}
```

Correct:

```java
class Child extends Parent {

    Child() {

        super();

        System.out.println("Child constructor");
    }
}
```

### Mistake 2: Using `super` Without Inheritance

The `super` keyword is used in a class that has a parent class.

It cannot be used as a general reference to an unrelated class.

### Mistake 3: Trying to Access Private Parent Variables

Incorrect:

```java
class Parent {

    private int value = 10;
}

class Child extends Parent {

    void display() {

        // Compilation error:
        // System.out.println(super.value);
    }
}
```

Private members cannot be accessed directly from the child class.

Use an accessible method provided by the parent class instead.

### Mistake 4: Confusing `super` and `super()`

- `super` is used to refer to accessible parent class members.
- `super()` is used to invoke a parent class constructor.

They are related but serve different purposes.

---

## 10. Best Practices

- Use `super` when you specifically need a parent class implementation.
- Use `super()` to initialize the parent portion of a child object.
- Avoid unnecessary use of `super` when there is no naming conflict or need to call the parent implementation.
- Keep constructors clear and initialize parent state through the appropriate constructor.
- Prefer meaningful inheritance relationships.

---

## 11. Summary

- `super` refers to the immediate parent class.
- `super.variable` accesses an accessible parent variable.
- `super.method()` calls a parent class method.
- `super()` calls the parent class constructor.
- `super(arguments)` calls a parameterized parent constructor.
- Parent constructors execute before child constructors.
- `super()` must be the first statement in a constructor.
- `this` refers to the current object, while `super` accesses the immediate parent class.

**Remember:** Use `super` to access parent class members and `super()` to call a parent class constructor.

---

## Navigation

- Previous: [Types of Inheritance](09-Types-of-Inheritance.md)
- Next: [Method Overriding](11-Method-Overriding.md)
- [Back to OOP README](README.md)
