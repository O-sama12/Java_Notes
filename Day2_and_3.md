# Primitive Data types
There are 5 core primitive data types are there which is: `int`, `byte`, `char`, `String` and `bool`.

## Reference Types
A data type whose variable holds a reference to an object rather than directly holding the object's data.

Consider the example:
```java
int number = 9959;
String name = "Osama";
```
Here int is primitive data types where as String is a reference type as the variable `name` refers to string object containing Osama.

There are four types of reference types:
- Class Types (We'll learn later).
- String Types (We'll learn later).
- Interface Types (We'll learn later).
- Enum Types (We'll learn later).

## Variable and Constants
In Java, a variable is a named memory location used to store a value of a specific data type, which can be changed during program execution.

To declare and initialize a variable in Java:
```Java
int maxSpeed = 567;
```
In java we use camelCase convention in declaring any variable(and methods).

Constants: It is a variable but unlike normal variable it's value won't be changed during program execution, it is declared with keyword `final` follow by the desired data type and it's name (see below example):
```java
final int MAX_SPEED = 160;
```
In java, we use   UPPER_SNAKE_CASE in declaring and initializing constants (see example above).
The following rules we must follow in declaring a variable in Java
1.  Every declaration needs a data type and a valid identifier (for example, int count;).
2.  Start with a letter, underscore (_), or dollar sign ($); after that, you can also use digits (0-9). No spaces or punctuation like -, @, or ..
3.  You cannot use Java keywords (like `class`, `int`, `return`) or reserved literals (`true`, `false`, `null`).
4.  You cannot declare two variables with the same name in the same block or scope (no shadowing a local variable inside a nested block either).
5.  Once `score` is declared as `int`, you cannot redeclare `score` as `String` in that same scope.
6.  End standalone declarations with a semicolon (`;`).

## Type casting in Java
In Java, type casting is explicitly converting a value from one data type to another by putting the target type in parentheses—like (int) 9.8—and is mainly used for narrowing primitives or downcasting objects.
Two type of Type Casting in Java:

- Primitive narrowing (explicit cast): double d = 9.8; int n = (int) d; → n becomes 9 (decimals are truncated, not rounded; large numbers can overflow).
- Object downcasting (explicit cast): Dog d = (Dog) animal; → safe only if animal actually holds a Dog (otherwise throws ClassCastException).

## Type Conversion in Java
In Java, type conversion is the automatic (implicit) changing of a value from one compatible data type to another by the compiler—without needing parentheses—and happens during widening primitives or upcasting objects.
Two Types of type conversion in Java:

- Primitive widening (automatic): int n = 10; double d = n; → d becomes 10.0 (a smaller type fits safely into a larger type: byte → short → int → long → float → double).
- Object upcasting (automatic): Animal a = new Dog(); → a subclass object is treated as its parent type, which is always safe.

In Java, type conversion is the automatic (implicit) changing of a value from one compatible data type to another by the compiler—without needing parentheses—and happens during widening primitives or upcasting objects.

## Operators and Scanner Class
In Java, operators are symbols that perform operations on variables and values, and Scanner (from `java.util.Scanner`) is a built-in class used to read input from the keyboard, files, or strings.

Here's the list of operators available in Java:

| Category | Common operators | Notes |
| --- | --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%` | `10` / `3` is `3` (integer division); `10` % `3` is `1`|
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=`	| `x += 5;` (compound assignment includes implicit narrowing in some cases) |
| Unary | `++`, `--`, `+`, `-`, `!`	| ++x increments before use; x++ increments after |
| Relational | `==`, `!=`, `>`, `<`, `>=`, `<=`	| Evaluate to boolean (true or false) |
| Logical	| `&&`, `&#124;&#124;`, `!` | `&&` and `&#124;&#124;` short-circuit (skip the right side if the result is already known) |
| Bitwise / Shift |	`&`, `&#124;`, `^`, `~`, `<<`, `>>`, | `>>>`	Operate on bits; `>>>` is unsigned right shift |
| Ternary	| `? :` |	`String label = (age >= 18) ? "Adult" : "Minor";` |
| TypeChecker | `instanceOf` | Checks if an object matches a type before casting |

Precedence tip: Parentheses () override order; don't rely on tricky operator-chaining in exams or production code.

`Scanner` (from `java.util.Scanner`) is a built-in class used to read input from the keyboard, files, or strings.

```java
import java.util.Scanner;

public class InputDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter name: ");
        String name = sc.nextLine();

        System.out.print("Enter age: ");
        int age = sc.nextInt();

        System.out.println(name + " is " + age);
        sc.close();
    }
}
```
