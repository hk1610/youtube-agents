<!-- Ahoy! This guide charts how to compile and run the Java number printer. -->
# Java Number Printer

This small, dependency-free Java project prints the integers **1 through 10**,
with one number on each line.

<!-- Arrr, a JDK supplies both the compiler and runtime for this voyage. -->
## Requirements

- Java Development Kit (JDK) 8 or later

<!-- Avast! Compile into a separate directory to keep generated files together. -->
## Compile and run

From the project root, compile the source and then launch the program:

```sh
mkdir -p out
javac -d out src/main/java/Main.java
java -cp out Main
```

<!-- Shiver me timbers, the output should match this sequence exactly. -->
## Expected output

```text
1
2
3
4
5
6
7
8
9
10
```
