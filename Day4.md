# Conditional Statements in Java

Conditional Statements are necessary in program that requires decision making

**There are 6 types of decision making ways in Java.**

1. If Statement: An if statement in Java is a fundamental decision-making control flow statement that runs a specific block of code only when a given condition evaluates to `true`. If the condition is `false` Java skips that block and continues executing the rest of program.

```java
public class Main{
    public static void main(String[] args) {
        int i = 98;
        if(i % 2 == 0) {
          System.out.println("Even");
        }
    }
}
```

2. If else Statement: Another variant of `if` in java but instead of skipping a `false` condition, that condition gets evaluated in else block, it will skip the block if the condition remain `false` even inside else block.

```java
public class Main {
    public static void main(String[] args) {
        int i = 97;
        if(i % 2 == 0) {
          System.out.println("Even");
        } else {
          System.out.println("Odd");
        }
    }
}
```

3. Else If Statement: Another variant of `if` in java but it have else if part.

```java
public class Main {
    public static void main(String[] args) {
        int i = -1;
        if(i > 0) {
          System.out.println("Positive");
        } else if (i < 0) {
          System.out.println("Negative");
        } else {
          System.out.println("Zero");
        }
    }
}
```

4. Nested Condition: A nested condition in Java (most commonly a nested `if` statement) is a conditional statement placed inside the body of another conditional statement (`if` or `else`). It allows you to check a secondary condition only if the outer condition evaluates to `true`.

```java
int age = 20;
boolean hasVoterID = true;

if (age >= 18) { // Outer condition
    if (hasVoterID) { // Inner (nested) condition
        System.out.println("Eligible to vote.");
    } else {
        System.out.println("Register for a voter ID first.");
    }
} else {
    System.out.println("Not old enough to vote.");
}
```

5. Switch Statement: A switch statement in Java is a multi-way decision-making statement that selects one block of code to execute from multiple options based on the value of a single variable or expression.

```java
public class SwitchExample {
    public static void main(String[] args) {
        int day = 3;

        switch (day) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            case 4:
                System.out.println("Thursday");
                break;
            case 5:
                System.out.println("Friday");
                break;
            default:
                System.out.println("Weekend");
                break;
        }
    }
}
```

6. the ternary operator (`? :`) is a shorthand conditional operator that takes three operands to evaluate a boolean condition and return one of two values.

```java
public class TernaryExample {
    public static void main(String[] args) {
        int a = 15;
        int b = 25;

        // If (a > b) is true, return a; otherwise, return b
        int max = (a > b) ? a : b;

        System.out.println("The larger number is: " + max);
    }
}
```
