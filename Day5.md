# Looping in Java

Looping statements in Java (also called iteration statements) are control flow structures that repeatedly execute a block of code as long as a specified boolean condition remains true. They eliminate redundant code and automate repetitive tasks.

There are 5 types of loops in java:

1. For Loop: A for loop in Java is a control flow statement that repeatedly executes a block of code a specific number of times as long as a given condition remains true.

```java
public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            System.out.println("Count: " + i);
        }
    }
}
```

2. While Loop: In Java, a while loop is a control flow statement that repeatedly executes a block of code as long as a given boolean condition remains `true`.⁠

```java
public class WhileExample {
    public static void main(String[] args) {
        int i = 1; // 1. Initialization

        // 2. Condition check
        while (i <= 5) {
            System.out.println("Count: " + i);
            i++; // 3. Update variable
        }
    }
}
```

3. Do-While: A do-while loop in Java is a post-test control flow statement that executes a block of code at least once before checking its boolean condition.

```java
public class DoWhileExample {
    public static void main(String[] args) {
        int count = 1;

        do {
            System.out.println("Count: " + count);
            count++;
        } while (count <= 5);
    }
}
```

4. Nested Loop: A nested loop in Java is a loop placed inside the body of another loop. It consists of an outer loop and one or more inner loops.

```java
public class NestedLoopExample {
    public static void main(String[] args) {
        // Outer loop runs 3 times (controls rows)
        for (int i = 1; i <= 3; i++) {
            
            // Inner loop runs 3 times for EACH outer loop iteration (controls columns)
            for (int j = 1; j <= 3; j++) {
                System.out.print(j + " ");
            }
            
            // Move to the next line after the inner loop finishes
            System.out.println();
        }
    }
}
```

5. For Each Loop: In Java, the for-each loop (also called the enhanced for loop) is a control flow statement used to traverse every element in an array or a collection (such as an ArrayList) sequentially from start to finish without using an index variable or counter.

```java
public class ForEachExample {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40};
        int sum = 0;

        // For-each loop automatically picks each number one by one
        for (int num : numbers) {
            System.out.println("Current element: " + num);
            sum += num;
        }

        System.out.println("Total sum: " + sum);
    }
}
```

## About break and continue
In Java, break completely terminates a loop (or switch statement), while continue skips only the current iteration and jumps to the next one. Both are jump statements used to control the normal execution flow inside for, while, and do-while loops.

```java
public class BreakContinueDemo {
    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            
            // Skip even numbers
            if (i % 2 == 0) {
                continue; 
            }

            // Stop the loop completely when i reaches 7
            if (i == 7) {
                break; 
            }

            System.out.println(i);
        }
        System.out.println("Loop finished.");
    }
}
```
