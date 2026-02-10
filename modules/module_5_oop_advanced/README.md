# Module 5: Advanced OOP

## Objectives
- **Inheritance** (`extends`).
- **Polymorphism** (Overriding).
- **Interfaces** vs **Abstract Classes**.

## Content
```java
interface Shape {
    double area();
}

class Circle implements Shape {
    // ...
}
```

## Exercises
1. Create an interface `PaymentMethod` with a method `pay(amount)`. Implement it in `CreditCard` and `PayPal` classes.
