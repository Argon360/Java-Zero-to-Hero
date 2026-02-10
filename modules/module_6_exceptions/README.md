# Module 6: Exceptions

## Objectives
- **Checked** vs **Unchecked** Exceptions.
- `try`, `catch`, `finally`, and `try-with-resources`.
- Creating custom exceptions.

## Content
```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero");
}
```

## Exercises
1. Create a custom exception `InvalidAgeException`.
2. Write a program that asks for user age and throws this exception if age < 18.
