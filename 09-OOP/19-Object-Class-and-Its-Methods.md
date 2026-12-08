# Object Class and Its Methods in Java

## 1. Introduction

In Java, the `Object` class is the root class of the entire class hierarchy.

It belongs to the `java.lang` package, which is automatically available in every Java program.

**Every Java class directly or indirectly inherits from the `Object` class**, unless it is the `Object` class itself.

This means that all Java objects inherit methods provided by the `Object` class.

### Example

```java
class Student {
    String name;
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student();

        System.out.println(s.toString());
    }
}
```

**Possible output:**

```text
Student@5acf9800
```

The exact output varies between executions and environments.

### Explanation

- `Student` does not explicitly extend another class.
- Therefore, Java automatically makes it a subclass of `Object`.
- The `toString()` method is inherited from `Object`.
- The default implementation displays the class name and a hash-code representation.

---

## 2. Why Is the Object Class Important?

The `Object` class provides common methods that can be used by different Java objects.

Its methods help with:

1. Comparing objects.
2. Representing objects as strings.
3. Obtaining hash codes.
4. Checking an object's runtime class.
5. Supporting object synchronization.
6. Supporting thread communication.

Some commonly used methods are:

| Method | Purpose |
|---|---|
| `toString()` | Returns a string representation of an object |
| `equals()` | Compares objects for equality |
| `hashCode()` | Returns an object's hash code |
| `getClass()` | Returns the runtime class of an object |
| `clone()` | Creates a field-by-field copy when cloning is supported |
| `wait()` | Makes a thread wait for a notification or timeout |
| `notify()` | Wakes one thread waiting on the object's monitor |
| `notifyAll()` | Wakes all threads waiting on the object's monitor |

We will focus on the most commonly encountered methods first.

---

## 3. toString() Method

The `toString()` method returns a string representation of an object.

Its general purpose is to provide readable information about an object.

### Syntax

```java
public String toString()
```

### Example 1: Default toString()

```java
class Student {

    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student("Ankita", 18);

        System.out.println(s.toString());
    }
}
```

**Possible output:**

```text
Student@5acf9800
```

The exact output is not guaranteed.

### Example 2: Overriding toString()

We can override `toString()` to provide meaningful information.

```java
class Student {

    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString() {
        return "Name: " + name + ", Age: " + age;
    }
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student("Ankita", 18);

        System.out.println(s.toString());
    }
}
```

**Output:**

```text
Name: Ankita, Age: 18
```

### Explanation

- `Student` inherits `toString()` from `Object`.
- We override the method to provide a custom representation.
- `System.out.println(s)` also calls `toString()` automatically for a non-null object.

---

## 4. equals() Method

The `equals()` method is used to compare two objects for equality.

By default, the implementation inherited from `Object` compares object identity, meaning whether both references refer to the same object.

A class can override `equals()` to define logical equality based on its data.

### Example 1: Default equals()

```java
class Student {

    String name;

    Student(String name) {
        this.name = name;
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student("Ankita");
        Student s2 = new Student("Ankita");

        System.out.println(s1.equals(s2));
    }
}
```

**Output:**

```text
false
```

### Explanation

Although both objects contain the same name, they are two separate objects.

The default `equals()` implementation does not compare their field values.

### Example 2: Overriding equals()

```java
import java.util.Objects;

class Student {

    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Student)) {
            return false;
        }

        Student other = (Student) obj;

        return age == other.age
                && Objects.equals(name, other.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student("Ankita", 18);
        Student s2 = new Student("Ankita", 18);

        System.out.println(s1.equals(s2));
    }
}
```

**Output:**

```text
true
```

### Explanation

- `equals()` is overridden to compare the student's name and age.
- `this == obj` checks whether both references point to the same object.
- `instanceof` checks whether the supplied object is a `Student`.
- The fields are compared to determine logical equality.
- `hashCode()` is also overridden to remain consistent with `equals()`.

**Important:** Whenever two objects are equal according to `equals()`, they must return the same hash code.

---

## 5. Difference Between == and equals()

Both can be used when comparing objects, but they have different purposes.

| `==` Operator | `equals()` Method |
|---|---|
| Compares object references | Uses the class's equality implementation |
| Checks whether references point to the same object | Can compare logical object data |
| Cannot be overridden | Can be overridden |
| Works with primitive values and references | Used with objects |

### Example

```java
class Student {

    String name;

    Student(String name) {
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Student)) {
            return false;
        }

        Student other = (Student) obj;

        return name.equals(other.name);
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student("Rahul");
        Student s2 = new Student("Rahul");

        System.out.println(s1 == s2);
        System.out.println(s1.equals(s2));
    }
}
```

**Output:**

```text
false
true
```

### Explanation

- `s1 == s2` is false because the references point to different objects.
- `s1.equals(s2)` is true because the overridden method compares their names.

---

## 6. hashCode() Method

The `hashCode()` method returns an integer hash code for an object.

Hash codes are commonly used by hash-based collections such as:

- `HashMap`
- `HashSet`
- `Hashtable`

### Syntax

```java
public int hashCode()
```

### Example

```java
class Student {

    String name;

    Student(String name) {
        this.name = name;
    }

    @Override
    public int hashCode() {
        return name.hashCode();
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student("Ankita");
        Student s2 = new Student("Ankita");

        System.out.println(s1.hashCode());
        System.out.println(s2.hashCode());
    }
}
```

**Output:**

The two printed hash codes will be equal because both objects contain the same name and use the same hash-code implementation.

### Important Rules

1. If two objects are equal according to `equals()`, they must have the same hash code.
2. Two objects with the same hash code are not necessarily equal.
3. Hash codes are not guaranteed to be unique.
4. If `equals()` is overridden, `hashCode()` should also be overridden consistently.

---

## 7. getClass() Method

The `getClass()` method returns the runtime class of an object.

It is useful when we need to inspect the actual class of an object.

### Syntax

```java
public final Class<?> getClass()
```

### Example

```java
class Student {
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student();

        System.out.println(s.getClass());
        System.out.println(s.getClass().getName());
    }
}
```

**Output:**

```text
class Student
Student
```

### Example with Inheritance

```java
class Animal {
}

class Dog extends Animal {
}

public class Main {

    public static void main(String[] args) {

        Animal a = new Dog();

        System.out.println(a.getClass().getName());
    }
}
```

**Output:**

```text
Dog
```

### Explanation

The reference type is `Animal`, but the actual object is `Dog`.

Therefore, `getClass()` returns the runtime class, `Dog`.

**Important:** `getClass()` is a final method, so it cannot be overridden.

---

## 8. clone() Method

The `clone()` method is used to create a field-by-field copy of an object.

It is a protected method in the `Object` class.

To support the traditional cloning mechanism, a class generally:

1. Implements the `Cloneable` marker interface.
2. Overrides `clone()` and makes it public.
3. Calls `super.clone()`.

### Example

```java
class Student implements Cloneable {

    String name;

    Student(String name) {
        this.name = name;
    }

    @Override
    public Student clone() {

        try {
            return (Student) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);
        }
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student("Ankita");

        Student s2 = s1.clone();

        System.out.println(s1.name);
        System.out.println(s2.name);
        System.out.println(s1 == s2);
    }
}
```

**Output:**

```text
Ankita
Ankita
false
```

### Explanation

- `Cloneable` is a marker interface.
- It indicates that the object supports the traditional cloning mechanism.
- `super.clone()` creates a field-by-field copy.
- The copied object is separate from the original object.

**Important:** The default cloning mechanism performs a shallow copy. If an object contains references to other mutable objects, those references are copied rather than recursively cloning the referenced objects.

Cloning is not always the best choice for copying objects. Copy constructors and factory methods are often easier to control.

---

## 9. wait(), notify() and notifyAll()

The `Object` class provides three methods used for communication between threads.

They are:

- `wait()`
- `notify()`
- `notifyAll()`

These methods are related to Java's object-monitor synchronization mechanism.

### wait()

The `wait()` method causes the current thread to wait until it is notified, interrupted, or its specified waiting time expires.

### notify()

The `notify()` method wakes one thread waiting on the same object's monitor.

### notifyAll()

The `notifyAll()` method wakes all threads waiting on the same object's monitor.

### Important Rules

1. These methods must be called while the current thread owns the object's monitor.
2. Calling them without owning the monitor results in `IllegalMonitorStateException`.
3. `wait()` releases the object's monitor while waiting.
4. A notified thread must reacquire the monitor before continuing.
5. Waiting should generally be performed inside a loop that checks the required condition.

These methods are important in multithreaded programming and will be studied in more detail when learning Java concurrency.

---

## 10. Important Object Class Methods

| Method | Description |
|---|---|
| `toString()` | Returns a string representation |
| `equals(Object obj)` | Compares objects for equality |
| `hashCode()` | Returns an integer hash code |
| `getClass()` | Returns the runtime class |
| `clone()` | Creates a field-by-field copy when supported |
| `wait()` | Makes the current thread wait |
| `notify()` | Wakes one waiting thread |
| `notifyAll()` | Wakes all waiting threads |
| `finalize()` | Deprecated and not recommended for resource cleanup |

**Note:** `finalize()` is deprecated for removal. Do not use it for resource management. Prefer `try-with-resources` and explicit cleanup methods when working with resources.

---

## 11. Common Mistakes

### Mistake 1: Assuming toString() Always Produces Readable Output

The default implementation usually displays the class name and a hash-code representation.

Override it when meaningful object information is needed.

### Mistake 2: Confusing == and equals()

- `==` compares references when used with objects.
- `equals()` follows the equality logic defined by the class.

### Mistake 3: Overriding equals() Without hashCode()

Equal objects must have the same hash code.

Always maintain this contract when overriding `equals()`.

### Mistake 4: Assuming hashCode() Is Unique

Different objects can have the same hash code.

A hash code is not a unique object identifier.

### Mistake 5: Assuming clone() Creates a Deep Copy

The traditional `Object.clone()` mechanism performs a shallow, field-by-field copy.

Referenced objects are not automatically cloned.

### Mistake 6: Calling wait() or notify() Without Synchronization

These methods require ownership of the object's monitor.

---

## 12. Best Practices

- Override `toString()` to provide useful object information.
- Override `equals()` when logical equality is needed.
- Override `hashCode()` whenever `equals()` is overridden.
- Use `getClass()` when runtime class information is genuinely needed.
- Prefer copy constructors or factory methods when they provide clearer copying behavior.
- Avoid using the deprecated `finalize()` method.
- Use `wait()` and notification methods only when their synchronization rules are understood.

---

## 13. Summary

- `Object` is the root class of Java's class hierarchy.
- Every Java class inherits its methods directly or indirectly.
- `toString()` provides a string representation of an object.
- `equals()` compares objects according to their equality implementation.
- `hashCode()` returns an integer used by hash-based collections.
- `getClass()` returns the runtime class of an object.
- `clone()` supports traditional field-by-field copying.
- `wait()`, `notify()`, and `notifyAll()` support thread communication.
- `finalize()` is deprecated and should not be used for cleanup.

**Remember:** The `Object` class provides common behavior that every Java object can inherit.

---

## Navigation

- Previous: [Association, Aggregation and Composition](18-Association-Aggregation-and-Composition.md)
- Next: [Packages and Access Modifiers](20-Packages-and-Access-Modifiers.md)
- [Back to OOP README](README.md)
