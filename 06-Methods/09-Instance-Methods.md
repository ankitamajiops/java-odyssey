# Instance Methods in Java

## 1. Introduction

An instance method is a method that belongs to an object of a class.

It is declared without the `static` keyword and is generally used to perform operations related to an object's data.

To call an instance method, we need to create an object of the class.

## 2. Syntax

```java
returnType methodName(parameters) {
    // Statements
}
```

Notice that the method is declared without the `static` keyword.

## 3. Example of an Instance Method

```java
public class Main {

    void greet() {
        System.out.println("Hello Java!");
    }

    public static void main(String[] args) {
        Main obj = new Main();

        obj.greet();
    }
}
```

**Output:**

```text
Hello Java!
```

**Explanation:**

1. `Main` is the class.
2. `obj` is an object created using `new Main()`.
3. `greet()` is an instance method.
4. `obj.greet()` calls the method using the object.

## 4. Instance Methods with Parameters

Instance methods can accept parameters just like static methods.

```java
public class Main {

    void displayName(String name) {
        System.out.println("Name: " + name);
    }

    public static void main(String[] args) {
        Main obj = new Main();

        obj.displayName("Ankita");
    }
}
```

**Output:**

```text
Name: Ankita
```

The method receives a `String` argument and displays it.

## 5. Instance Methods with Return Values

An instance method can also return a value.

```java
public class Main {

    int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        Main obj = new Main();

        int result = obj.add(10, 20);

        System.out.println("Sum = " + result);
    }
}
```

**Output:**

```text
Sum = 30
```

The `add()` method calculates the sum and returns it to the calling statement.

## 6. Accessing Instance Variables

One important feature of instance methods is that they can directly access instance variables of the same object.

```java
public class Student {

    String name = "Ankita";
    int age = 18;

    void displayDetails() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }

    public static void main(String[] args) {
        Student student = new Student();

        student.displayDetails();
    }
}
```

**Output:**

```text
Name: Ankita
Age: 18
```

**Explanation:**

- `name` and `age` are instance variables.
- `displayDetails()` is an instance method.
- The method directly accesses the instance variables belonging to the current object.

## 7. The this Keyword in Instance Methods

The `this` keyword refers to the current object.

It is useful when an instance variable and a method parameter have the same name.

```java
public class Student {

    String name;

    void setName(String name) {
        this.name = name;
    }

    void display() {
        System.out.println("Name: " + this.name);
    }

    public static void main(String[] args) {
        Student student = new Student();

        student.setName("Ankita");
        student.display();
    }
}
```

**Output:**

```text
Name: Ankita
```

**Explanation:**

- `this.name` refers to the instance variable.
- `name` refers to the method parameter.
- `this.name = name` assigns the parameter value to the instance variable.

## 8. Multiple Objects and Instance Methods

Each object has its own instance variables.

Therefore, the same instance method can work with different object data.

```java
public class Student {

    String name;

    void setName(String studentName) {
        name = studentName;
    }

    void display() {
        System.out.println("Student: " + name);
    }

    public static void main(String[] args) {

        Student student1 = new Student();
        Student student2 = new Student();

        student1.setName("Ankita");
        student2.setName("Rahul");

        student1.display();
        student2.display();
    }
}
```

**Output:**

```text
Student: Ankita
Student: Rahul
```

**Explanation:**

1. Two objects are created.
2. Each object gets its own `name` variable.
3. The same `setName()` method assigns different values.
4. The `display()` method prints the data of the object on which it is called.

## 9. Static Methods vs Instance Methods

| Static Method | Instance Method |
|---|---|
| Belongs to the class | Belongs to an object |
| Declared using `static` | Declared without `static` |
| Can be called using the class name | Called using an object |
| Does not require an object for invocation | Requires an object for invocation |
| Cannot directly access instance members | Can directly access instance and static members |
| Does not have a `this` reference | Has access to `this` |

## 10. Important Rules

1. Instance methods are declared without the `static` keyword.
2. They are called using an object reference.
3. They can directly access instance variables and other instance methods of the current object.
4. They can also directly access static members of the class.
5. They can accept parameters and return values.
6. The `this` keyword can be used to refer to the current object.
7. A static method cannot directly call an instance method without an object reference.

## 11. Common Mistakes

### Mistake 1: Calling an instance method directly from main()

Incorrect:

```java
public class Main {

    void display() {
        System.out.println("Hello!");
    }

    public static void main(String[] args) {
        display(); // Compilation error
    }
}
```

Correct:

```java
public class Main {

    void display() {
        System.out.println("Hello!");
    }

    public static void main(String[] args) {
        Main obj = new Main();
        obj.display();
    }
}
```

The `main()` method is static, so we need an object to call the instance method.

### Mistake 2: Using this inside a static method

The `this` keyword cannot be used inside a static method because it refers to the current object, and a static method is not associated with a particular object.

## 12. Summary

An instance method belongs to an object of a class and is declared without the `static` keyword.

It is called using an object and can directly access the instance variables and other instance methods of that object.

Instance methods are especially useful when working with object-specific data.

---

**Previous Topic:** [Static Methods](08-Static-Methods.md)

**Next Topic:** [Method Overloading](10-Method-Overloading.md)
