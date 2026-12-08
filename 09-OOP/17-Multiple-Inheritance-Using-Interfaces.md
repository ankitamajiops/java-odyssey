# Multiple Inheritance Using Interfaces in Java

## 1. Introduction

Multiple inheritance is an OOP concept in which a class inherits features from more than one parent.

In some programming languages, a class can directly inherit from multiple classes.

However, **Java does not support multiple inheritance through classes**.

Instead, Java allows a class to implement multiple interfaces.

This provides a way to combine behaviors defined by different interfaces.

### Simple Example

Imagine a smartphone that can:

- Make calls.
- Take photographs.
- Connect to the internet.

These behaviors can be represented using different interfaces, and one `SmartPhone` class can implement all of them.

---

## 2. Why Does Java Not Support Multiple Inheritance Through Classes?

Consider two parent classes that contain methods with the same name.

If a child class inherits both methods, Java would need to determine which implementation should be used.

This can create ambiguity.

Java avoids this particular ambiguity by not allowing a class to extend multiple classes directly.

### Example of Unsupported Syntax

```java
class A {
    void display() {
        System.out.println("Class A");
    }
}

class B {
    void display() {
        System.out.println("Class B");
    }
}

// Invalid Java syntax:
// class C extends A, B {
// }
```

A Java class can extend only one class.

However, it can implement multiple interfaces.

---

## 3. Multiple Inheritance Using Interfaces

Java allows a class to implement more than one interface.

### Syntax

```java
interface InterfaceOne {
    void methodOne();
}

interface InterfaceTwo {
    void methodTwo();
}

class MyClass implements InterfaceOne, InterfaceTwo {

    public void methodOne() {
        // Implementation
    }

    public void methodTwo() {
        // Implementation
    }
}
```

The class implements the methods declared by both interfaces.

---

## 4. Example: Implementing Two Interfaces

```java
interface Printable {

    void print();
}

interface Showable {

    void show();
}

class Document implements Printable, Showable {

    @Override
    public void print() {
        System.out.println("Printing document");
    }

    @Override
    public void show() {
        System.out.println("Showing document");
    }
}

public class Main {

    public static void main(String[] args) {

        Document d = new Document();

        d.print();
        d.show();
    }
}
```

**Output:**

```text
Printing document
Showing document
```

### Explanation

- `Printable` declares the `print()` method.
- `Showable` declares the `show()` method.
- `Document` implements both interfaces.
- The class provides implementations for both methods.

This is multiple inheritance using interfaces.

---

## 5. Example: A Smartphone with Multiple Behaviors

Consider a smartphone that supports calling and taking photographs.

We can represent these behaviors using two interfaces.

```java
interface Camera {

    void takePhoto();
}

interface MusicPlayer {

    void playMusic();
}

class SmartPhone implements Camera, MusicPlayer {

    @Override
    public void takePhoto() {
        System.out.println("Taking a photo");
    }

    @Override
    public void playMusic() {
        System.out.println("Playing music");
    }
}

public class Main {

    public static void main(String[] args) {

        SmartPhone phone = new SmartPhone();

        phone.takePhoto();
        phone.playMusic();
    }
}
```

**Output:**

```text
Taking a photo
Playing music
```

### Explanation

The `SmartPhone` class implements two interfaces:

- `Camera`
- `MusicPlayer`

It provides the behavior required by both interfaces.

This makes it possible to combine different capabilities in one class.

---

## 6. Multiple Interface References

An object of a class that implements multiple interfaces can be referred to using any of those interface types.

### Example

```java
interface Camera {

    void takePhoto();
}

interface MusicPlayer {

    void playMusic();
}

class SmartPhone implements Camera, MusicPlayer {

    @Override
    public void takePhoto() {
        System.out.println("Photo captured");
    }

    @Override
    public void playMusic() {
        System.out.println("Music playing");
    }
}

public class Main {

    public static void main(String[] args) {

        SmartPhone phone = new SmartPhone();

        Camera c = phone;
        MusicPlayer m = phone;

        c.takePhoto();
        m.playMusic();
    }
}
```

**Output:**

```text
Photo captured
Music playing
```

### Explanation

The same `SmartPhone` object is referenced through two different interface references.

- `c` can access methods declared by `Camera`.
- `m` can access methods declared by `MusicPlayer`.

Both references point to the same object.

---

## 7. An Interface Extending Multiple Interfaces

Java also allows an interface to extend more than one interface.

### Syntax

```java
interface InterfaceOne {
    void methodOne();
}

interface InterfaceTwo {
    void methodTwo();
}

interface InterfaceThree extends InterfaceOne, InterfaceTwo {
    void methodThree();
}
```

Here, `InterfaceThree` inherits the contracts of both parent interfaces.

A concrete class implementing `InterfaceThree` must implement all three methods.

### Example

```java
interface Camera {

    void takePhoto();
}

interface MusicPlayer {

    void playMusic();
}

interface SmartDevice extends Camera, MusicPlayer {

    void connectToWiFi();
}

class SmartPhone implements SmartDevice {

    @Override
    public void takePhoto() {
        System.out.println("Taking photo");
    }

    @Override
    public void playMusic() {
        System.out.println("Playing music");
    }

    @Override
    public void connectToWiFi() {
        System.out.println("Connected to WiFi");
    }
}

public class Main {

    public static void main(String[] args) {

        SmartPhone phone = new SmartPhone();

        phone.takePhoto();
        phone.playMusic();
        phone.connectToWiFi();
    }
}
```

**Output:**

```text
Taking photo
Playing music
Connected to WiFi
```

### Explanation

- `Camera` defines camera behavior.
- `MusicPlayer` defines music behavior.
- `SmartDevice` extends both interfaces.
- `SmartPhone` implements `SmartDevice`.
- Therefore, `SmartPhone` must implement all inherited abstract methods.

---

## 8. Handling Default Method Conflicts

Interfaces can contain default methods with implementations.

If a class implements two interfaces that provide unrelated default methods with the same signature, Java requires the class to resolve the conflict explicitly.

### Example

```java
interface A {

    default void display() {
        System.out.println("Default method from A");
    }
}

interface B {

    default void display() {
        System.out.println("Default method from B");
    }
}

class C implements A, B {

    @Override
    public void display() {
        System.out.println("Resolved in class C");
    }
}

public class Main {

    public static void main(String[] args) {

        C obj = new C();

        obj.display();
    }
}
```

**Output:**

```text
Resolved in class C
```

### Explanation

- Interface `A` defines a default `display()` method.
- Interface `B` also defines a default `display()` method.
- Class `C` implements both interfaces.
- Both interfaces provide a method with the same signature.
- Therefore, class `C` overrides `display()` to resolve the conflict.

### Calling a Specific Interface's Default Method

A class can explicitly call a particular interface's default implementation using `InterfaceName.super.methodName()`.

For example:

```java
class C implements A, B {

    @Override
    public void display() {
        A.super.display();
        B.super.display();
    }
}
```

This calls both interface implementations.

---

## 9. Rules of Multiple Inheritance Using Interfaces

1. A Java class can implement multiple interfaces.
2. Multiple interface names are separated by commas.
3. A concrete class must implement all inherited abstract methods.
4. An abstract class can leave some inherited abstract methods unimplemented.
5. An interface can extend multiple interfaces.
6. A class can extend one class and implement multiple interfaces.
7. If multiple interfaces provide conflicting default methods, the implementing class must resolve the conflict.
8. Interface static methods are not inherited as instance methods.
9. A class implementing an interface must provide public implementations of its abstract methods.

---

## 10. Common Mistakes

### Mistake 1: Using `extends` for Multiple Classes

Incorrect:

```java
// Invalid:
// class C extends A, B {
// }
```

A class can extend only one class.

### Mistake 2: Forgetting to Implement Interface Methods

A concrete class must implement all inherited abstract methods.

### Mistake 3: Forgetting the `public` Modifier

Interface abstract methods are implicitly public.

Their implementations cannot use weaker access.

### Mistake 4: Ignoring Default Method Conflicts

When two unrelated interfaces provide conflicting default methods, the implementing class must resolve the conflict.

### Mistake 5: Confusing `extends` and `implements`

- A class uses `extends` to inherit a class.
- A class uses `implements` to implement interfaces.
- An interface uses `extends` to inherit other interfaces.

---

## 11. Class Inheritance vs Multiple Interface Implementation

| Class Inheritance | Multiple Interface Implementation |
|---|---|
| A class extends another class | A class implements interfaces |
| A class can extend only one class | A class can implement multiple interfaces |
| Inherits class members | Follows contracts and inherits eligible interface methods |
| Uses `extends` | Uses `implements` |
| Supports single class inheritance | Supports multiple interface implementation |

---

## 12. Best Practices

- Use interfaces to represent separate capabilities.
- Keep each interface focused on a clear responsibility.
- Use meaningful interface names.
- Avoid unnecessarily large interfaces.
- Resolve default method conflicts explicitly.
- Prefer interface references when they make code more flexible.
- Combine interfaces when a class genuinely needs multiple capabilities.

---

## 13. Summary

- Java does not support multiple inheritance through classes.
- Java supports multiple inheritance of type through interfaces.
- A class can implement multiple interfaces.
- An interface can extend multiple interfaces.
- A class can extend one class and implement multiple interfaces.
- Default method conflicts must be resolved when necessary.
- Multiple interfaces help combine different capabilities in one class.

**Remember:** Java allows one class to extend one class but implement multiple interfaces.

---

## Navigation

- Previous: [Interfaces in Java](16-Interfaces.md)
- Next: [Association, Aggregation and Composition](18-Association-Aggregation-and-Composition.md)
- [Back to OOP README](README.md)
