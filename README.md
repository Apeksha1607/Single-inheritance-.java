
# Single Inheritance Example in Java

This repository contains a simple Java program demonstrating the concept of **single inheritance**.

## Description

The program consists of two classes:

- `inheritance` (parent class):  
  This class contains two integer variables `a` and `b`, and a method `setValues(int x, int y)` to initialize these variables.

- `Addition` (child class):  
  This class extends the `inheritance` class and inherits its properties. It has an additional method `add()` that calculates and prints the sum of `a` and `b`.

## How It Works

1. An object of the `Addition` class is created.
2. The `setValues` method from the parent class is called to set the values of `a` and `b`.
3. The `add` method in the child class is called to compute and display the addition of the two numbers.

## Code Example

```java
package singleinheritance;

public class inheritance {
    int a, b;
    void setValues(int x, int y) {
        a = x;
        b = y;
    }
}

class Addition extends inheritance {
    void add() {
        int result = a + b;
        System.out.println("Addition = " + result);
    }
    
    public static void main(String[] args) {
        Addition obj = new Addition();
        obj.setValues(18, 25);
        obj.add();
    }
}
````

## Output

```
Addition = 43
```

## Usage

To run the program, compile the `inheritance.java` file and execute the `Addition` class. It will print the sum of the two numbers set using the `setValues` method.

---

