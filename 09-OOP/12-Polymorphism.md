# Polymorphism in Java

## 1. What is Polymorphism?

**Polymorphism** is one of the four fundamental pillars of Object-Oriented Programming (OOP).

The word polymorphism comes from two words:

- **Poly** means many.
- **Morph** means forms.

Therefore, polymorphism means **one thing having many forms**.

In Java, polymorphism allows the same method name or reference to represent different behaviors depending on the context.

### Real-Life Example

Consider a person who can perform different roles:

- As a student, the person studies.
- As a team member, the person collaborates.
- As a developer, the person writes code.

The same person performs different actions depending on the role.

Similarly, in Java, polymorphism allows objects to behave differently through a common interface.

---

## 2. Why Do We Need Polymorphism?

Without polymorphism, we may need separate code for every class or object.

Polymorphism allows us to write flexible and reusable code.

For example, different animals can have their own implementations of the same `sound()` method.

Instead of calling completely different methods for every animal, we can use a common parent reference and call `sound()`.

---

## 3. Types of Polymorphism in Java

Java mainly supports two types of polymorphism:

1. Compile-Time Polymorphism
2. Runtime Polymorphism

<escape>```text
              Polymorphism
                   |
          -------------------
          |                 |
          v                 v
   Compile-Time          Runtime
   Polymorphism        Polymorphism
          |                 |
          v                 v
   Method Overloading  Method Overriding
```</escape>

### 1. Compile-Time Polymorphism

It is achieved through method overloading.

The compiler determines which overloaded method should be called based on the arguments provided.

### 2. Runtime Polymorphism

It is achieved through method overriding.

The JVM determines which overridden instance method implementation should execute based on the actual object.

We will study these two types separately in the next guide.

---

## 4. Polymorphism Using Method Overloading

Method overloading means creating multiple methods with the same name but different parameter lists.

### Example

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }

    double add(double a, double b) {
        return a + b;
    }
}

public class Main {

    public static void main(String[] args) {

        Calculator c = new Calculator();

        System.out.println(c.add(10, 20));
        System.out.println(c.add(10, 20, 30));
        System.out.println(c.add(5.5, 4.5));
    }
}
```

**Output:**

```text
30
60
10.0
```

### Explanation

The `Calculator` class contains three methods named `add()`.

However, their parameter lists are different.

- `add(int, int)` accepts two integers.
- `add(int, int, int)` accepts three integers.
- `add(double, double)` accepts two double values.

The compiler selects the appropriate method based on the arguments.

This is compile-time polymorphism.

---

## 5. Polymorphism Using Method Overriding

Method overriding occurs when a child class provides its own implementation of a method inherited from its parent class.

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

public class Main {

    public static void main(String[] args) {

        Dog d = new Dog();
        Cat c = new Cat();

        d.sound();
        c.sound();
    }
}
```

**Output:**

```text
Dog barks
Cat meows
```

### Explanation

- `Animal` is the parent class.
- `Dog` and `Cat` are child classes.
- Both child classes override the `sound()` method.
- Each class provides different behavior.

The same method name produces different results depending on the object.

---

## 6. Runtime Polymorphism Using Parent Class References

One of the most important features of runtime polymorphism is that a parent class reference can refer to a child class object.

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

public class Main {

    public static void main(String[] args) {

        Animal a;

        a = new Dog();
        a.sound();

        a = new Cat();
        a.sound();
    }
}
```

**Output:**

```text
Dog barks
Cat meows
```

### Explanation

Consider:

```java
Animal a;
```

This declares a reference variable of type `Animal`.

Now:

```java
a = new Dog();
```

The reference points to a `Dog` object.

When we call:

```java
a.sound();
```

Java executes the overridden `sound()` method belonging to `Dog`.

Similarly:

```java
a = new Cat();
a.sound();
```

executes the `Cat` implementation.

**Important:** The reference type determines which members are accessible at compile time, while the actual object type determines which overridden instance method executes at runtime.

---

## 7. Upcasting in Polymorphism

**Upcasting** means assigning a child class object to a parent class reference.

It is commonly used in runtime polymorphism.

### Example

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

        Animal a = new Dog();

        a.eat();

        // a.bark(); // Compilation error
    }
}
```

**Output:**

```text
Animal is eating
```

### Explanation

```java
Animal a = new Dog();
```

- `Animal` is the reference type.
- `Dog` is the actual object type.
- This is upcasting.
- The reference can access members available through the `Animal` type.
- It cannot directly call `bark()` because `bark()` is not declared in `Animal`.

The child-specific method can be accessed through a suitable downcast when appropriate.

---

## 8. Dynamic Method Dispatch

**Dynamic method dispatch** is the mechanism through which Java selects the overridden method implementation at runtime.

### Example

```java
class Parent {

    void display() {
        System.out.println("Parent display");
    }
}

class Child extends Parent {

    @Override
    void display() {
        System.out.println("Child display");
    }
}

public class Main {

    public static void main(String[] args) {

        Parent p = new Child();

        p.display();
    }
}
```

**Output:**

```text
Child display
```

### Explanation

- The reference type is `Parent`.
- The actual object is `Child`.
- Both classes define `display()`.
- Java selects the `Child` implementation at runtime.

This process is called dynamic method dispatch.

---

## 9. Advantages of Polymorphism

### 1. Code Reusability

A common parent reference or interface can be used with different child objects.

### 2. Flexibility

The same method call can produce different behavior for different objects.

### 3. Easy Maintenance

New child classes can be introduced without rewriting every part of the program that uses the parent type.

### 4. Extensibility

Programs can support new implementations while keeping a common structure.

### 5. Reduced Code Duplication

Common operations can be handled through shared methods and types.

---

## 10. Polymorphism vs Inheritance

| Inheritance | Polymorphism |
|---|---|
| Allows a class to acquire members from another class | Allows one interface or method call to represent different behaviors |
| Uses `extends` for class inheritance | Uses overloading and overriding in common examples |
| Focuses on code reuse and class relationships | Focuses on flexible behavior |
| Creates parent-child relationships | Can use those relationships to support runtime behavior |

Inheritance can help achieve runtime polymorphism, but the two concepts are not identical.

---

## 11. Common Mistakes

### Mistake 1: Confusing Overloading and Overriding

- Overloading uses the same method name with different parameter lists.
- Overriding provides a new implementation of an inherited method.

### Mistake 2: Thinking the Reference Type Determines the Overridden Method

In runtime polymorphism, the actual object type determines which overridden instance method executes.

### Mistake 3: Calling Child-Only Methods Through a Parent Reference

A parent reference cannot directly access members that are declared only in the child class.

### Mistake 4: Thinking Static Methods Are Overridden

Static methods are hidden rather than overridden.

Runtime polymorphism through dynamic method dispatch applies to overridden instance methods.

### Mistake 5: Forgetting Inheritance

Ordinary class-based method overriding requires an inheritance relationship.

---

## 12. Best Practices

- Use polymorphism when different classes share a common behavior.
- Prefer parent class or interface references when working with multiple implementations.
- Use `@Override` when overriding methods.
- Keep common behavior in appropriate parent classes or interfaces.
- Avoid unnecessary inheritance relationships.
- Use clear method names that describe the intended behavior.

---

## 13. Summary

- Polymorphism means one thing having many forms.
- It is one of the four pillars of OOP.
- Java supports compile-time and runtime polymorphism.
- Method overloading is an example of compile-time polymorphism.
- Method overriding is an example of runtime polymorphism.
- Parent class references can refer to child class objects.
- Dynamic method dispatch selects the overridden instance method at runtime.
- Upcasting is commonly used in runtime polymorphism.

**Remember:** Polymorphism allows the same method call or common reference to work with different behaviors depending on the context.

---

## Navigation

- Previous: [Method Overriding](11-Method-Overriding.md)
- Next: [Compile-Time and Runtime Polymorphism](13-Compile-Time-and-Runtime-Polymorphism.md)
- [Back to OOP README](README.md)
