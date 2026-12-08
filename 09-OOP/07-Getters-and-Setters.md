# Getters and Setters in Java

## 1. Introduction

In Java, **getters and setters** are methods used to access and modify the private variables of a class.

They are commonly used to implement encapsulation.

- A **getter** retrieves the value of a private variable.
- A **setter** updates the value of a private variable.

Instead of accessing variables directly, we use these methods to control how data is accessed and modified.

---

## 2. Why Do We Need Getters and Setters?

Consider this class:

```java
class Student {
    private int age;
}
```

Because `age` is private, we cannot access it directly from another class.

For example:

```java
public class Main {
    public static void main(String[] args) {

        Student s = new Student();

        // This causes a compilation error
        // s.age = 20;
    }
}
```

To access or modify `age`, we can create getter and setter methods inside the `Student` class.

---

## 3. Getter Method

A **getter method** is used to retrieve the value of a private variable.

### Syntax

```java
public dataType getVariableName() {
    return variableName;
}
```

### Example

```java
class Student {

    private int age;

    public int getAge() {
        return age;
    }
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student();

        System.out.println("Age: " + s.getAge());
    }
}
```

**Output:**

```text
Age: 0
```

### Explanation

- `getAge()` is a getter method.
- Its return type is `int`.
- It returns the value stored in `age`.
- Since `age` is an instance variable and has not been initialized, Java assigns it the default value `0`.

---

## 4. Setter Method

A **setter method** is used to modify the value of a private variable.

### Syntax

```java
public void setVariableName(dataType value) {
    variableName = value;
}
```

### Example

```java
class Student {

    private int age;

    public void setAge(int a) {
        age = a;
    }
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student();

        s.setAge(20);

        System.out.println("Age: " + s.getAge());
    }
}
```

The above example needs a getter to compile. Here is the complete version:

```java
class Student {

    private int age;

    public void setAge(int a) {
        age = a;
    }

    public int getAge() {
        return age;
    }
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student();

        s.setAge(20);

        System.out.println("Age: " + s.getAge());
    }
}
```

**Output:**

```text
Age: 20
```

### Explanation

- `setAge(20)` calls the setter.
- The value `20` is passed as an argument.
- The setter assigns that value to the private variable `age`.
- `getAge()` returns the updated value.

---

## 5. Using `this` Keyword in Setters

When the parameter name and instance variable name are the same, Java needs a way to distinguish them.

The `this` keyword refers to the current object.

### Example

```java
class Student {

    private int age;

    public void setAge(int age) {
        this.age = age;
    }

    public int getAge() {
        return this.age;
    }
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student();

        s.setAge(19);

        System.out.println(s.getAge());
    }
}
```

**Output:**

```text
19
```

### Explanation

```java
this.age = age;
```

- `this.age` refers to the instance variable.
- `age` refers to the method parameter.

The statement assigns the parameter value to the object's instance variable.

---

## 6. Adding Validation in Setters

One important advantage of setters is that we can validate values before storing them.

### Example

```java
class Student {

    private int age;

    public void setAge(int age) {

        if (age > 0 && age <= 100) {
            this.age = age;
        } else {
            System.out.println("Invalid age");
        }
    }

    public int getAge() {
        return age;
    }
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student();

        s.setAge(19);
        System.out.println("Age: " + s.getAge());

        s.setAge(-5);
        System.out.println("Age: " + s.getAge());
    }
}
```

**Output:**

```text
Age: 19
Invalid age
Age: 19
```

### Explanation

- The setter checks whether the age is within the accepted range.
- If valid, the value is stored.
- If invalid, the existing value remains unchanged.

This helps prevent invalid data from entering the object.

---

## 7. Complete Example Using Getters and Setters

Let's create a `Student` class with multiple private variables.

```java
class Student {

    private String name;
    private int age;
    private double marks;

    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        if (age > 0) {
            this.age = age;
        }
    }

    public void setMarks(double marks) {
        if (marks >= 0 && marks <= 100) {
            this.marks = marks;
        }
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    public double getMarks() {
        return marks;
    }
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student();

        s.setName("Ankita");
        s.setAge(19);
        s.setMarks(95.5);

        System.out.println("Name: " + s.getName());
        System.out.println("Age: " + s.getAge());
        System.out.println("Marks: " + s.getMarks());
    }
}
```

**Output:**

```text
Name: Ankita
Age: 19
Marks: 95.5
```

### Explanation

The `Student` class contains three private variables:

- `name`
- `age`
- `marks`

Setter methods update these variables, while getter methods retrieve their values.

The validation conditions help ensure that age and marks contain acceptable values.

---

## 8. Getter Without Setter

Sometimes, we want a variable to be readable but not directly changeable after initialization.

In that case, we can provide a getter without a setter.

### Example

```java
class Employee {

    private final int employeeId = 101;

    public int getEmployeeId() {
        return employeeId;
    }
}

public class Main {
    public static void main(String[] args) {

        Employee e = new Employee();

        System.out.println("Employee ID: " + e.getEmployeeId());
    }
}
```

**Output:**

```text
Employee ID: 101
```

Here:

- `employeeId` is declared `private final`.
- The getter allows other classes to read its value.
- No setter is provided.
- The value cannot be reassigned after initialization.

---

## 9. Getter and Setter Naming Conventions

Java follows common naming conventions for getters and setters.

| Variable | Getter | Setter |
|---|---|---|
| `name` | `getName()` | `setName()` |
| `age` | `getAge()` | `setAge()` |
| `marks` | `getMarks()` | `setMarks()` |
| `salary` | `getSalary()` | `setSalary()` |

For boolean variables, a getter often uses the `is` prefix.

Example:

```java
private boolean active;

public boolean isActive() {
    return active;
}

public void setActive(boolean active) {
    this.active = active;
}
```

---

## 10. Getters and Setters vs Direct Variable Access

| Direct Access | Getters and Setters |
|---|---|
| Accesses variables directly | Uses methods to access variables |
| Less control over modifications | Allows controlled modifications |
| Validation is not built into direct assignment | Validation can be added in setters |
| Can expose internal data | Supports encapsulation |

---

## 11. Common Mistakes

### Mistake 1: Forgetting the Return Statement

Incorrect:

```java
public int getAge() {
    age;
}
```

Correct:

```java
public int getAge() {
    return age;
}
```

### Mistake 2: Using the Wrong Return Type

Incorrect:

```java
public void getAge() {
    return age;
}
```

Correct:

```java
public int getAge() {
    return age;
}
```

### Mistake 3: Forgetting to Assign the Setter Parameter

Incorrect:

```java
public void setAge(int age) {
    age = age;
}
```

Correct:

```java
public void setAge(int age) {
    this.age = age;
}
```

### Mistake 4: Making Variables Public

If variables are public, other classes can bypass the getter and setter methods.

Prefer private variables when implementing encapsulation.

---

## 12. Best Practices

- Declare fields as `private` by default.
- Use meaningful getter and setter names.
- Use `this` when parameter names match instance variable names.
- Add validation where necessary.
- Avoid creating setters for values that should not be modified.
- Do not create unnecessary getters and setters for every field automatically.
- Keep methods simple and focused.

---

## 13. Summary

- Getters retrieve private variable values.
- Setters modify private variable values.
- Getters usually begin with `get`.
- Boolean getters often begin with `is`.
- Setters usually begin with `set`.
- Setters can contain validation logic.
- Getters and setters help implement encapsulation.
- A class does not always need both a getter and a setter.

**Remember:** A getter reads data, while a setter updates data.

---

## Navigation

- Previous: [Encapsulation in Java](06-Encapsulation.md)
- Next: [Inheritance in Java](08-Inheritance.md)
- [Back to OOP README](README.md)
