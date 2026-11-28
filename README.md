# Install JDK and Configure Java Environment

## 1. Project Overview

This project demonstrates the installation of Java Development Kit (JDK), configuration of Java environment variables, and execution of a simple Java program.

## 2. Tools and Technologies Used

- Operating System: Windows 10 (64-bit)
- JDK: Eclipse Temurin JDK 25.0.5.1 (LTS)
- Code Editor: Visual Studio Code
- Language: Java

## 3. Installation Steps

1. Downloaded Eclipse Temurin JDK from the official Adoptium website.
2. Installed JDK using the Windows MSI installer.
3. Configured the JAVA_HOME environment variable.
4. Added the JDK bin directory to the system PATH.
5. Verified the installation using java -version and javac -version.

## 4. Environment Configuration

JAVA_HOME:

`C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot`

PATH:

`%JAVA_HOME%\bin`

## 5. Verification

Executed the following commands in Command Prompt:

```bash
java -version
javac -version
echo %JAVA_HOME%
```

The commands displayed the installed Java version and JDK installation path successfully.

## 6. Hello World Program

Created a file named HelloWorld.java.

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World!");
        System.out.println("Java environment configured successfully!");
    }
}
```

### Compilation

```bash
javac HelloWorld.java
```

### Execution

```bash
java HelloWorld
```

### Output

```text
Hello World!
Java environment configured successfully!
```

## 7. Screenshots

### JDK Version Verification
![JDK Version](01- JDK version check.png)

### Java Program Execution
![Java Program](02-Java program.png)

### JAVA_HOME Configuration
![JAVA_HOME](03-Java home.png)

### PATH Configuration
![PATH](04-Path.png)

## 8. Problems Faced and Solutions

- The JDK installer showed Change, Repair, and Remove options because JDK was already installed.
- Verified the existing installation instead of reinstalling it.
- Checked the JAVA_HOME and PATH configurations.
- Verified Java and Javac versions successfully.

## 9. What I Learned

- How to install JDK on Windows.
- Difference between JDK, JVM, and bytecode.
- How to configure JAVA_HOME and PATH.
- How to compile Java programs using javac.
- How to execute Java programs using java.
- How to use Visual Studio Code for Java development.

## 10. Conclusion

Successfully installed Eclipse Temurin JDK, configured the Java environment, and compiled and executed my first Java program.