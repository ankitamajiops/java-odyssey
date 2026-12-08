# Class and Object in Java

## 1. Introduction

Classes and objects are the foundation of Object-Oriented Programming (OOP) in Java.

Java uses classes to define the structure and behavior of objects. An object is an instance of a class.

For example, consider a real-world car:

- A car has properties such as brand, color, and speed.
- A car has behaviors such as starting, stopping, and accelerating.

In Java, we can represent these properties and behaviors using a class and its objects.

## 2. What Is a Class?

A **class** is a blueprint or template used to create objects.

It defines:

- **Fields:** Variables that store the data or properties of an object.
- **Methods:** Functions that define the behavior of an object.

### Syntax

```java
class ClassName {

    // Fields
    dataType variableName;

    // Method
    returnType methodName() {
        // Method body
    }
}
```

### Example

```java
class Student {

    String name;
    int age;

    void study() {
        System.out.println("Student is studying.");
    }
}
```

In this example:

- `Student` is the class name.
- `name` and `age` are instance variables.
- `study()` is a method.

The class defines what a student object will contain and what it can do.

## 3. What Is an Object?

An **object** is an instance of a class.

It represents a specific entity and has:

1. **State:** The data or properties of the object.
2. **Behavior:** The actions the object can perform.
3. **Identity:** The characteristic that distinguishes one object from another.

For example, two students can belong to the same `Student` class but have different names and ages.

## 4. Creating an Object in Java

We use the `new` keyword to create an object in Java.

### Syntax

```java
ClassName objectName = new ClassName();
```

This statement has three important parts:

- `ClassName`: The type of object we want to create.
- `objectName`: The reference variable used to refer to the object.
- `new ClassName()`: Creates an object using the class constructor.

### Example

```java
class Student {

    String name;
    int age;

    void study() {
        System.out.println(name + " is studying.");
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.name = "Ankita";
        s1.age = 18;

        System.out.println("Name: " + s1.name);
        System.out.println("Age: " + s1.age);

        s1.study();
    }
}
```

### Output

```text
Name: Ankita
Age: 18
Ankita is studying.
```

### Explanation

1. We define a class named `Student`.
2. We declare two instance variables: `name` and `age`.
3. We define a method named `study()`.
4. Inside `main()`, we create an object using `new Student()`.
5. We assign values to the object's variables.
6. We call the `study()` method using the object reference.

## 5. Accessing Members of a Class

We use the **dot (`.`) operator** to access the accessible fields and methods of an object.

### Accessing Variables

```java
Student s1 = new Student();

s1.name = "Rahul";
s1.age = 20;
```

### Calling Methods

```java
s1.study();
```

Here, `s1` is the object reference, and the dot operator is used to access its members.

## 6. Understanding Multiple Objects

We can create multiple objects from the same class.

Each object has its own instance variables and can maintain independent data.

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

- `s1` refers to the first Student object.
- `s2` refers to the second Student object.
- Both objects belong to the same class.
- Each object maintains its own `name` and `age` values.

Changing the data of `s1` does not automatically change the data of `s2`.

## 7. Instance Variables and Default Values

Variables declared inside a class but outside methods, constructors, and blocks are called **instance variables** when they are non-static.

Every object gets its own set of instance variables.

If an instance variable is not explicitly initialized, Java assigns it a default value.

### Default Values

| Data Type | Default Value |
|---|---|
| `byte` | `0` |
| `short` | `0` |
| `int` | `0` |
| `long` | `0L` |
| `float` | `0.0f` |
| `double` | `0.0d` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Reference types | `null` |

### Example

```java
class Student {

    String name;
    int age;
    boolean isEnrolled;

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Enrolled: " + isEnrolled);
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
Name: null
Age: 0
Enrolled: false
```

**Important:** Local variables declared inside methods do not receive automatic default values. They must be initialized before use.

## 8. Reference Variables and Objects

Consider the statement:

```java
Student s1 = new Student();
```

There are two different concepts here:

- **Object:** The actual instance created by `new Student()`.
- **Reference variable:** `s1`, which stores a reference to that object.

A reference variable is not the object itself. It allows us to access the object.

### Example

```java
Student s1 = new Student();

Student s2 = s1;
```

Here, `s1` and `s2` refer to the same object.

Therefore, changes made through either reference are visible through the other.

```java
s1.name = "Ankita";

System.out.println(s2.name);
```

Output:

```text
Ankita
```

This happens because both references point to the same object.

## 9. Understanding null References

A reference variable can contain `null`, which means it does not currently refer to an object.

### Example

```java
Student s1 = null;
```

If we try to access an instance member using this reference, Java throws a `NullPointerException`.

For example:

```java
s1.display();
```

This fails because `s1` does not refer to an object.

### Safe Practice

Check whether a reference is `null` before accessing its members when it may not refer to an object.

```java
if (s1 != null) {
    s1.display();
}
```

## 10. How Objects Are Stored in Memory

At a beginner level, remember these concepts:

- Objects created using `new` are generally allocated in the heap.
- Reference variables hold references that allow code to access objects.
- Local variables are commonly associated with method execution and stack frames.
- The Java Virtual Machine manages memory and can reclaim objects that are no longer reachable through garbage collection.

The exact physical representation and memory optimizations are handled by the JVM.

## 11. Class vs Object

| Class | Object |
|---|---|
| A blueprint or template | An instance of a class |
| Defines fields and methods | Contains its own instance data |
| Declared using the `class` keyword | Commonly created using `new` |
| Defines the structure | Represents a specific entity |
| One class can create many objects | Each object belongs to a class |

### Real-Life Example

Think of a house blueprint:

- The blueprint represents a **class**.
- Each actual house built using that blueprint represents an **object**.
- Different houses can have different colors, sizes, and owners.

Similarly, one Java class can be used to create multiple objects with different data.

## 12. Common Mistakes

1. **Forgetting the `new` keyword**

   Incorrect:

   ```java
   Student s1;
   ```

   This only declares a reference variable. It does not create an object.

   Correct:

   ```java
   Student s1 = new Student();
   ```

2. **Accessing an object through a null reference**

   Calling an instance method using a null reference causes a `NullPointerException`.

3. **Confusing a class with an object**

   A class defines the structure, while an object is an instance created from that class.

4. **Assuming different objects share instance variables**

   Each object has its own instance variables. Static variables are shared at the class level.

5. **Using local variables without initialization**

   Local variables must be assigned a value before they are used.

## 13. Summary

- A class is a blueprint used to create objects.
- An object is an instance of a class.
- Classes contain fields and methods.
- The `new` keyword is commonly used to create objects.
- The dot operator accesses an object's accessible members.
- Every object has its own instance variables.
- Instance variables receive default values if not explicitly initialized.
- Reference variables refer to objects; they are not the objects themselves.
- A `null` reference does not refer to an object.
- Multiple references can point to the same object.

---

**Previous Topic:** [Introduction to OOP](./01-Introduction-to-OOP.md)

**Next Topic:** [Constructors in Java](./03-Constructors-in-Java.md)

**Back to Section:** [09 - OOP](./README.md)
