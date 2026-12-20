# Day 1
### Definition of Java Lang
Java = A popular, versatile, high-level, object oriented programming language, designed so that code can run on almost any device without needing to be rewritten.
### JRE vs JVM vs JDK
| JVM | JRE | JDK |
| --- | --- | --- |
| Java Virtual Machine | Java Runtime Environment | Java Development Kit |
| Runs compiled `.class` bytecode | Provides the setup to run Java apps | Lets you write, compile, debug, and run Java apps |
| Class loader, memory areas, interpreter, JIT compiler | JVM plus standard Java class libraries | JRE plus tools like `javac`, `javadoc`, and debuggers |
| Embedded inside the JRE | Users who only run Java programs | Developers building Java programs |
| Platform-dependent build | Platform-dependent build | Platform-dependent build |
### Java Compilation and Execution
The javac compiler translates human-readable .java source code into platform-independent .class bytecode, which the JVM then converts into OS-specific machine code to run on any device.
### Java Program Structure
```java
// 1. Package Declaration (Optional - groups related classes)
package com.example.app;

// 2. Import Statements (Optional - brings in built-in or external libraries)
import java.util.Scanner;

// 3. Class Definition (Mandatory - must match the .java filename)
public class HelloWorld {

    // 4. Main Method (Mandatory entry point for standalone apps)
    public static void main(String[] args) {
        
        // 5. Statements & Expressions (Your actual logic)
        System.out.println("Hello, Java!");
    }
}
```
### Main Method
The main() method is the starting point where the JVM begins executing your program. Its exact signature is:
```java
public static void main(String[] args)
```
| Keyword | Meaning and Purposes |
| --- | --- |
| `public` | Makes the method accessible from anywhere so the external JVM can call it. |
| `static` | Allows the JVM to run `main()` without creating an object of the class first. |
| `void` | Indicates the method does not return any value when it finishes. |
| `main()` | The specific method name the JVM looks for at startup. |
| `string[] args` | Captures command-line arguments passed to the program as an array of strings. |
### Printing Outputs
Java uses `System.out` object to send text to console.
- `System.out.println(...)`: Prints the text and moves the cursor to a **new line**.
- `System.out.print(...)`: Prints the text and keeps the cursor on the **same line**.
- `System.out.printf(...)`: Prints formatted text using placeholders like `%s` (string), `%d` (integer), and `%.2f` (decimal).
```Java
System.out.print("Hello ");
System.out.println("World!");          // Output: Hello World! (then new line)
System.out.printf("Score: %d", 95);    // Output: Score: 95
```
### Comments and Naming Conventions
There are 3 types of comments:
- Single Line : // (Used for quick inline code)
- Multi line : /* */ (Used to block out larger explanations or disable code)
- JavaDoc: /** ... */ (Used above classes/methods to generate HTML documentation)

| Elements | Conventions | Examples |
| --- | --- | --- |
| Classes & Interfaces | PascalCase | `BankAccount` |
| Methods & Variables | camelCase | `calculateSimpleInterest()` |
| Constants | UPPER_SNAKE_CASE | `MAX_SPEED` |
| Packages | lowercase | `com.company.project;` |
