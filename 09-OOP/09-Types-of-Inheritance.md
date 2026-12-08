# Types of Inheritance in Java

## 1. Introduction

Inheritance is one of the four fundamental principles of Object-Oriented Programming (OOP).

It allows one class to acquire accessible properties and methods from another class.

Java supports different types of inheritance. These types describe how classes are connected to one another.

The main types are:

1. Single Inheritance
2. Multilevel Inheritance
3. Hierarchical Inheritance
4. Multiple Inheritance
5. Hybrid Inheritance

**Important:** Java supports single, multilevel and hierarchical inheritance directly through classes. Multiple and hybrid inheritance involving multiple parent classes are not supported through classes, but certain forms can be achieved using interfaces.

---

## 2. Single Inheritance

**Single inheritance** occurs when one child class inherits from one parent class.

### Structure

```text
    Parent
      |
      v
    Child
```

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

        Dog d = new Dog();

        d.eat();
        d.bark();
    }
}
```

**Output:**

```text
Animal is eating
Dog is barking
```

### Explanation

- `Animal` is the parent class.
- `Dog` is the child class.
- `Dog` inherits the accessible `eat()` method from `Animal`.
- The `Dog` class also has its own `bark()` method.

This is called single inheritance because one child class extends one parent class.

---

## 3. Multilevel Inheritance

**Multilevel inheritance** occurs when a class inherits from another child class, forming a chain of inheritance.

### Structure

```text
      Animal
         |
         v
       Dog
         |
         v
     Puppy
```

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

class Puppy extends Dog {

    void weep() {
        System.out.println("Puppy is weeping");
    }
}

public class Main {

    public static void main(String[] args) {

        Puppy p = new Puppy();

        p.eat();
        p.bark();
        p.weep();
    }
}
```

**Output:**

```text
Animal is eating
Dog is barking
Puppy is weeping
```

### Explanation

- `Dog` inherits from `Animal`.
- `Puppy` inherits from `Dog`.
- Therefore, `Puppy` can access the inherited methods from both classes, provided they are accessible.
- `Puppy` also has its own method called `weep()`.

This forms a chain of inheritance.

---

## 4. Hierarchical Inheritance

**Hierarchical inheritance** occurs when multiple child classes inherit from the same parent class.

### Structure

```text
          Animal
          /    \
         v      v
       Dog      Cat
```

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

class Cat extends Animal {

    void meow() {
        System.out.println("Cat is meowing");
    }
}

public class Main {

    public static void main(String[] args) {

        Dog d = new Dog();
        Cat c = new Cat();

        d.eat();
        d.bark();

        c.eat();
        c.meow();
    }
}
```

**Output:**

```text
Animal is eating
Dog is barking
Animal is eating
Cat is meowing
```

### Explanation

- `Animal` is the common parent class.
- `Dog` and `Cat` are separate child classes.
- Both child classes inherit the accessible `eat()` method.
- Each child class also defines its own method.

This is called hierarchical inheritance because multiple child classes share one parent class.

---

## 5. Multiple Inheritance

**Multiple inheritance** occurs when one child class inherits from more than one parent class.

### General Structure

```text
    Parent A     Parent B
        \         /
         \       /
          v     v
           Child
```

Java does not support multiple inheritance through classes.

For example, the following code is invalid:

```java
class A {
    void display() {
        System.out.println("Class A");
    }
}

class B {
    void show() {
        System.out.println("Class B");
    }
}

// Invalid Java syntax:
// class C extends A, B {
// }
```

A Java class cannot extend two classes at the same time.

### Why Doesn't Java Support It Through Classes?

One reason is the potential ambiguity when two parent classes provide methods with the same signature.

The child class may have no obvious way to decide which implementation should be used.

This is commonly illustrated by the diamond problem.

Java avoids this form of ambiguity by not allowing a class to extend multiple classes.

---

## 6. Multiple Inheritance Using Interfaces

Although Java does not support multiple inheritance through classes, a class can implement multiple interfaces.

### Example

```java
interface Printable {

    void print();
}

interface Showable {

    void show();
}

class Demo implements Printable, Showable {

    public void print() {
        System.out.println("Printing...");
    }

    public void show() {
        System.out.println("Showing...");
    }
}

public class Main {

    public static void main(String[] args) {

        Demo d = new Demo();

        d.print();
        d.show();
    }
}
```

**Output:**

```text
Printing...
Showing...
```

### Explanation

- `Printable` is an interface.
- `Showable` is another interface.
- `Demo` implements both interfaces.
- `Demo` provides implementations of both abstract methods.

This allows a class to receive multiple sets of interface requirements.

We will study interfaces in detail in a later guide.

---

## 7. Hybrid Inheritance

**Hybrid inheritance** is a combination of two or more types of inheritance.

For example, a design might combine hierarchical and multilevel inheritance.

### Conceptual Structure

```text
           Animal
           /    \
          v      v
        Dog      Cat
         |
         v
       Puppy
```

This structure combines:

- Hierarchical inheritance: `Dog` and `Cat` inherit from `Animal`.
- Multilevel inheritance: `Puppy` inherits from `Dog`.

Java can implement this particular structure through classes because it does not require a class to extend multiple parent classes.

However, Java does not support hybrid inheritance when its design requires multiple class inheritance.

Interfaces can be used when a design requires multiple types or capabilities.

---

## 8. Comparison of Inheritance Types

| Type | Description | Supported Through Classes? |
|---|---|---|
| Single | One child inherits from one parent | Yes |
| Multilevel | Inheritance occurs in a chain | Yes |
| Hierarchical | Multiple children share one parent | Yes |
| Multiple | One child inherits from multiple parents | No |
| Hybrid | Combination of inheritance types | Partially, depending on structure |

---

## 9. Important Points to Remember

1. Java uses the `extends` keyword for class inheritance.
2. A class can directly extend only one class.
3. A class can implement multiple interfaces.
4. Multilevel inheritance creates a chain of parent-child relationships.
5. Hierarchical inheritance allows multiple child classes to share a parent.
6. Multiple class inheritance is not supported in Java.
7. Hybrid inheritance can be implemented when the class structure does not require multiple parent classes.
8. Interfaces help Java support multiple inheritance of type and certain behavior.

---

## 10. Common Mistakes

### Mistake 1: Extending Multiple Classes

Incorrect:

```java
// Invalid Java syntax
class C extends A, B {
}
```

A class can extend only one class.

### Mistake 2: Confusing Multilevel and Hierarchical Inheritance

Multilevel inheritance:

```text
A
|
B
|
C
```

Hierarchical inheritance:

```text
    A
   / \
  B   C
```

The first forms a chain, while the second has multiple child classes sharing one parent.

### Mistake 3: Thinking Interfaces and Classes Are the Same

Classes and interfaces have different purposes and rules.

A class extends another class, while a class implements an interface.

### Mistake 4: Assuming Every Hybrid Structure Is Invalid

Hybrid inheritance is not entirely prohibited. Java can implement combinations that do not require multiple class inheritance.

---

## 11. Summary

- Single inheritance: one child class inherits from one parent.
- Multilevel inheritance: inheritance forms a chain.
- Hierarchical inheritance: multiple child classes inherit from one parent.
- Multiple inheritance: one child inherits from multiple parents.
- Hybrid inheritance: a combination of inheritance types.
- Java supports single, multilevel and hierarchical inheritance through classes.
- Java does not support multiple class inheritance.
- Interfaces allow a class to implement multiple interfaces.

**Remember:** Java supports multiple inheritance through interfaces, not by extending multiple classes.

---

## Navigation

- Previous: [Inheritance in Java](08-Inheritance.md)
- Next: [The super Keyword](10-The-super-Keyword.md)
- [Back to OOP README](README.md)
