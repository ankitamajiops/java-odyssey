# Encapsulation in Java

## 1. What is Encapsulation?

**Encapsulation** is one of the four fundamental principles of Object-Oriented Programming (OOP).

It is the process of **combining data (variables) and the methods that operate on that data into a single unit (class)** while controlling how that data can be accessed.

In Java, encapsulation is commonly achieved by:

- Declaring class variables as `private`.
- Providing `public` methods to access or modify those variables when needed.

This prevents outside code from directly changing an object's internal data.

### Real-Life Example

Consider a bank account.

You cannot directly change the balance stored in the bank's system. Instead, you use operations such as depositing or withdrawing money.

Similarly, in Java, we can protect variables and allow controlled access through methods.

---

## 2. Why Do We Need Encapsulation?

Without encapsulation, other classes can directly modify an object's data, potentially creating invalid values.

For example:

```java
class Student {
    public int age;
}
```

We can directly assign an invalid age:

```java
public class Main {
    public static void main(String[] args) {
        Student s = new Student();

        s.age = -10;

        System.out.println(s.age);
    }
}
```

**Output:**

```text
-10
```

This is problematic because a negative age is not valid.

Encapsulation helps us control such changes.

---

## 3. How to Achieve Encapsulation in Java

We generally follow two steps:

1. Declare the data members as `private`.
2. Create `public` methods to access or update those members.

### Example

```java
class Student {

    private int age;

    public void setAge(int a) {
        if (a > 0) {
            age = a;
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
    }
}
```

**Output:**

```text
Age: 19
```

### Explanation

- `private int age;` protects the age variable from direct access outside the `Student` class.
- `setAge()` provides controlled access to update the age.
- The condition checks whether the supplied age is valid.
- `getAge()` returns the stored age.
- `s.setAge(19)` updates the age through the public method.

---

## 4. Understanding Data Hiding

**Data hiding** means restricting direct access to the internal data of a class.

Java provides access modifiers to control visibility.

For example:

```java
class Employee {

    private double salary;

    public void setSalary(double amount) {
        if (amount >= 0) {
            salary = amount;
        }
    }

    public double getSalary() {
        return salary;
    }
}
```

Here, `salary` cannot be directly accessed from another class because it is declared `private`.

Instead, the class provides methods to interact with it.

**Important:** Data hiding is an important part of encapsulation, but encapsulation also involves organizing data and related methods together.

---

## 5. Example: Bank Account Using Encapsulation

Let's understand encapsulation with a practical example.

```java
class BankAccount {

    private double balance;

    public void deposit(double amount) {

        if (amount > 0) {
            balance += amount;
            System.out.println("Deposit successful");
        } else {
            System.out.println("Invalid amount");
        }
    }

    public void withdraw(double amount) {

        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("Withdrawal successful");
        } else {
            System.out.println("Invalid withdrawal");
        }
    }

    public double getBalance() {
        return balance;
    }
}

public class Main {

    public static void main(String[] args) {

        BankAccount account = new BankAccount();

        account.deposit(5000);
        account.withdraw(1500);

        System.out.println("Balance: " + account.getBalance());
    }
}
```

**Output:**

```text
Deposit successful
Withdrawal successful
Balance: 3500.0
```

### Explanation

- `balance` is declared `private`.
- `deposit()` allows a valid amount to be added.
- `withdraw()` checks whether the requested amount is positive and does not exceed the balance.
- `getBalance()` provides read access to the balance.
- The balance cannot be directly modified from outside the class.

This is an example of controlled access to data.

---

## 6. Direct Access vs Encapsulated Access

| Direct Access | Encapsulated Access |
|---|---|
| Variables may be public | Variables are usually private |
| Data can be changed directly | Changes happen through methods |
| Limited control over values | Validation can be performed |
| Less protection for internal data | Better data protection |

---

## 7. Advantages of Encapsulation

### 1. Data Protection

It prevents outside classes from directly modifying private variables.

### 2. Controlled Access

We can decide how other classes read or modify the data.

### 3. Data Validation

Methods can check values before updating variables.

### 4. Maintainability

Internal implementation can be changed without necessarily changing how other classes use the class.

### 5. Better Code Organization

Data and the methods related to that data remain together inside a class.

---

## 8. Encapsulation vs Abstraction

Both are important OOP concepts, but they serve different purposes.

| Encapsulation | Abstraction |
|---|---|
| Combines data and methods into a class | Hides unnecessary implementation details |
| Controls access to data | Focuses on exposing essential functionality |
| Commonly uses private fields and public methods | Commonly uses abstract classes and interfaces |
| Focuses on data protection and controlled access | Focuses on what an object does |

**Example:**

- Encapsulation: Keeping a bank account's balance private.
- Abstraction: Providing a simple `withdraw()` operation without exposing the internal implementation.

---

## 9. Common Mistakes

### Mistake 1: Declaring Variables as Public

```java
public int age;
```

This allows direct modification from outside the class.

**Better approach:**

```java
private int age;
```

### Mistake 2: Forgetting Validation

A setter that accepts every value may still allow invalid data.

```java
public void setAge(int age) {
    this.age = age;
}
```

**Better approach:**

```java
public void setAge(int age) {
    if (age > 0) {
        this.age = age;
    }
}
```

### Mistake 3: Thinking Every Private Variable Needs a Setter

Not every variable needs to be changeable.

Sometimes, providing only a getter is better. This is useful when a value should be readable but not directly changed after initialization.

### Mistake 4: Making Every Method Public

Only methods that need to be accessed from outside the class should be public. Internal helper methods can be private.

---

## 10. Best Practices

- Keep fields `private` by default.
- Provide public methods only when external access is required.
- Validate values before modifying important data.
- Avoid unnecessary setters.
- Use meaningful method names such as `getAge()`, `setAge()` and `deposit()`.
- Keep the internal implementation separate from the public interface.

---

## 11. Summary

- Encapsulation is one of the four pillars of OOP.
- It combines data and related methods inside a class.
- It controls access to an object's internal data.
- Private variables help achieve data hiding.
- Public methods provide controlled access.
- Validation can prevent invalid data from being stored.
- Encapsulation improves security, maintainability and code organization.

**Remember:** Encapsulation means protecting an object's internal data and providing controlled ways to interact with it.

---

## Navigation

- Previous: [Instance and Static Members](05-Instance-and-Static-Members.md)
- Next: [Getters and Setters](07-Getters-and-Setters.md)
- [Back to OOP README](README.md)
