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
