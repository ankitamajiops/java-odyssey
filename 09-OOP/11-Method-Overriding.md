# Method Overriding in Java

## 1. What is Method Overriding?

**Method overriding** is an important concept in Object-Oriented Programming (OOP).

It occurs when a child class provides its own implementation of a method that is already defined in its parent class.

The overridden method generally has:

- The same method name.
- The same parameter list.
- A compatible return type.

Method overriding allows a child class to provide specialized behavior while maintaining the same method interface as its parent class.

### Real-Life Example

Consider an `Animal` class with a method called `sound()`.

Different animals make different sounds:

- A dog barks.
- A cat meows.
- A cow moos.

Instead of using the same implementation for every animal, each child class can override the `sound()` method.

---

## 2. Why Do We Need Method Overriding?

Suppose a parent class has a method that prints a general message.

Different child classes may need different behavior.

Without overriding, we might have to create differently named methods for each child class.

Method overriding allows related classes to use the same method name while providing their own implementations.

---

## 3. Syntax of Method Overriding

```java
class Parent {

    void display() {
        // Parent implementation
    }
}

class Child extends Parent {

    @Override
    void display() {
        // Child implementation
    }
}
```

Here:

- `Parent` contains the original method.
- `Child` inherits from `Parent`.
- `Child` provides a new implementation of `display()`.
- `@Override` tells the compiler that the method is intended to override an inherited method.

---

## 4. Simple Example of Method Overriding

```java
class Animal {

    void sound() {
        System.out.println("Animal makes a sound");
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
    }
}
```

**Output:**

```text
Dog barks
```

### Explanation

- `Animal` defines the `sound()` method.
- `Dog` extends `Animal`.
- `Dog` overrides the inherited `sound()` method.
- When `d.sound()` is called, the `Dog` implementation executes.

The child class's implementation replaces the inherited behavior for that method call.

---

## 5. Method Overriding with Multiple Child Classes

Different child classes can override the same parent method in different ways.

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
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {

    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

class Cow extends Animal {

    @Override
    void sound() {
        System.out.println("Cow moos");
    }
}

public class Main {

    public static void main(String[] args) {

        Dog d = new Dog();
        Cat c = new Cat();
        Cow cow = new Cow();

        d.sound();
        c.sound();
        cow.sound();
    }
}
```

**Output:**

```text
Dog barks
Cat meows
Cow moos
```

### Explanation

All three child classes inherit from `Animal`.

Each child class provides its own implementation of `sound()`.

Therefore, the same method name produces different behavior depending on the object.

---

## 6. The `@Override` Annotation

Java provides the `@Override` annotation to indicate that a method is intended to override a method from a superclass.

### Example

```java
class Parent {

    void show() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {

    @Override
    void show() {
        System.out.println("Child method");
    }
}
```

### Why Use `@Override`?

It helps the compiler detect mistakes.

For example:

```java
class Parent {

    void display() {
        System.out.println("Parent");
    }
}

class Child extends Parent {

    @Override
    void displays() {
        System.out.println("Child");
    }
}
```

The compiler reports an error because `displays()` does not correctly override `display()`.

**Best practice:** Use `@Override` whenever you intend to override an inherited method.

---

## 7. Method Overriding and the `super` Keyword

Sometimes, a child class wants to use the parent implementation and then add its own behavior.

The `super` keyword allows this.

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

- `super.sound()` calls the parent class implementation.
- The next statement executes the child class implementation.
- Both messages are printed.

---

## 8. Rules of Method Overriding

1. The child class must inherit from the parent class.
2. The overriding method must have the same name and parameter list.
3. The return type must be the same or compatible according to Java's covariant return type rules.
4. The overriding method cannot use a more restrictive access level than the overridden method.
5. A `final` method cannot be overridden.
6. A `private` method is not inherited and therefore cannot be overridden.
7. Static methods are hidden, not overridden.
8. Constructors cannot be overridden.
9. The `@Override` annotation is recommended.

---

## 9. Method Overriding and Access Modifiers

An overriding method cannot reduce the visibility of the parent method.

For example:

```java
class Parent {

    public void display() {
        System.out.println("Parent");
    }
}

class Child extends Parent {

    @Override
    public void display() {
        System.out.println("Child");
    }
}
```

This is valid because both methods are public.

However, the following is invalid:

```java
class Parent {

    public void display() {
        System.out.println("Parent");
    }
}

class Child extends Parent {

    // Compilation error: weaker access
    // protected void display() {
    //     System.out.println("Child");
    // }
}
```

A public method cannot be overridden with a protected or private method.

---

## 10. Covariant Return Type

Java allows an overriding method to return a subtype of the return type declared by the parent method.

This is called a **covariant return type**.

### Example

```java
class Animal {
}

class Dog extends Animal {
}

class Parent {

    Animal getObject() {
        return new Animal();
    }
}

class Child extends Parent {

    @Override
    Dog getObject() {
        return new Dog();
    }
}
```

Here:

- The parent method returns `Animal`.
- The child method returns `Dog`.
- `Dog` is a subclass of `Animal`.
- Therefore, the return type is compatible.

---

## 11. Method Overriding vs Method Overloading

These two concepts are different.

| Method Overriding | Method Overloading |
|---|---|
| Usually occurs between parent and child classes | Can occur within the same class |
| Requires inheritance for ordinary class overriding | Does not require inheritance |
| Same method name and parameter list | Same method name with different parameter lists |
| Provides specialized inherited behavior | Provides multiple ways to call a method |
| Supports runtime polymorphism | Supports compile-time polymorphism |

### Example of Overloading

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

### Example of Overriding

```java
class Parent {

    void show() {
        System.out.println("Parent");
    }
}

class Child extends Parent {

    @Override
    void show() {
        System.out.println("Child");
    }
}
```

---

## 12. Common Mistakes

### Mistake 1: Changing the Parameter List

Incorrect:

```java
class Parent {

    void display(int a) {
    }
}

class Child extends Parent {

    // This is overloading, not overriding.
    void display() {
    }
}
```

The parameter list is different, so the child method does not override the parent method.

### Mistake 2: Reducing Access Visibility

An overriding method cannot have more restrictive access than the parent method.

### Mistake 3: Overriding a Final Method

A method declared with `final` cannot be overridden.

### Mistake 4: Forgetting the `@Override` Annotation

The code may still compile if the method correctly overrides its parent, but using `@Override` helps detect accidental mistakes.

### Mistake 5: Assuming Static Methods Are Overridden

Static methods belong to the class rather than being dynamically dispatched as instance methods. A child class can hide a static method, but this is not method overriding.

---

## 13. Best Practices

- Use `@Override` whenever you intend to override a method.
- Keep the method signature compatible with the parent method.
- Do not reduce the access level of an overridden method.
- Use `super.method()` when the parent implementation is also needed.
- Override methods only when the child class needs specialized behavior.
- Keep overriding methods clear and focused.

---

## 14. Summary

- Method overriding occurs when a child class provides its own implementation of an inherited method.
- The method name and parameter list must match.
- The return type must be compatible.
- `@Override` helps detect mistakes.
- `super.method()` calls the parent implementation.
- A final method cannot be overridden.
- Private methods are not inherited.
- Static methods are hidden, not overridden.
- Method overriding supports runtime polymorphism.

**Remember:** Method overriding allows a child class to change or specialize the behavior of an inherited method.

---

## Navigation

- Previous: [The super Keyword](10-The-super-Keyword.md)
- Next: [Polymorphism in Java](12-Polymorphism.md)
- [Back to OOP README](README.md)
