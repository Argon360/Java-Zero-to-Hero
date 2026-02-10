# Module 4: OOP Basics

## Objectives
- Define **Classes** and instantiate **Objects**.
- Understand **Constructors** and `this`.
- Encapsulation (Getters/Setters).

## Content
```java
public class Dog {
    private String name;

    public Dog(String name) {
        this.name = name;
    }

    public void bark() {
        System.out.println("Woof!");
    }
}
```

## Exercises
1. Create a `BankAccount` class with `deposit()` and `withdraw()` methods. Ensure balance cannot be negative.
