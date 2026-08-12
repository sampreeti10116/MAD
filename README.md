# Practical-1: Kotlin Programming Concepts

## Aim
To develop Kotlin programs demonstrating fundamental programming concepts such as variables, type conversion, input/output, control flow, functions, recursion, arrays, ArrayLists, classes, constructors, operator overloading, and matrix operations.

## Objectives

This practical covers the following Kotlin concepts:

1. Declaring and displaying variables of different data types.
2. Performing type conversions between common data types.
3. Accepting and displaying student information.
4. Using conditional expressions to check odd and even numbers.
5. Using the `when` expression to display month names.
6. Creating and using user-defined functions.
7. Implementing recursion for factorial calculation.
8. Working with arrays, loops, sorting, and array display functions.
9. Finding the maximum value from an `ArrayList`.
10. Creating classes, constructors, properties, and member functions.
11. Understanding operator overloading and performing matrix operations.

## Practical Contents

### 1.1 Store & Display Values in Different Variables
Create and display variables using the following Kotlin data types:

- Integer (`Int`)
- Double (`Double`)
- Float (`Float`)
- Long (`Long`)
- Short (`Short`)
- Byte (`Byte`)
- Character (`Char`)
- Boolean (`Boolean`)
- String (`String`)

### 1.2 Type Conversion
Demonstrate type conversion operations such as:

- Integer to Double
- String to Integer
- String to Double

Common Kotlin functions include:
- `toDouble()`
- `toInt()`

### 1.3 Scan Student Information
Accept and display student details such as:

- Name
- Enrolment Number
- Branch
- Semester
- Age
- Other relevant information

This demonstrates standard input using Kotlin's `readLine()` or `Scanner`.

### 1.4 Check Odd or Even Numbers
Accept a number from the user and determine whether it is odd or even using a conditional expression directly within `println()`.

Example concept:

```kotlin
println(if (number % 2 == 0) "Even" else "Odd")
```

### 1.5 Display Month Name
Use Kotlin's `when` expression to display the month name corresponding to a number entered by the user.

For example:
- `1` → January
- `2` → February
- ...
- `12` → December

### 1.6 User-Defined Function
Create a function that accepts two numbers and performs:

- Addition
- Subtraction
- Multiplication
- Division

This demonstrates function declaration, parameters, return values, and function calls.

### 1.7 Factorial Calculation with Recursion
Calculate the factorial of a number using a recursive function.

For a positive integer `n`:

`n! = n × (n-1) × (n-2) × ... × 1`

Base case:

`0! = 1`

### 1.8 Working with Arrays
Demonstrate array operations using:

- `Arrays.deepToString()`
- `contentDeepToString()`
- `IntArray.joinToString()`

Also demonstrate different loop and range expressions such as:

- `..`
- `downTo`
- `until`
- `step`

Perform integer array sorting in two ways:

1. Without using built-in sorting functions.
2. Using Kotlin's built-in sorting functions.

### 1.9 Find Maximum Number from ArrayList
Create an `ArrayList` of integers and find the maximum number.

The program should demonstrate iteration through an `ArrayList` and comparison of its elements.

### 1.10 Class and Constructor Creation
Create a `Car` class with properties such as:

- Type
- Model
- Price
- Owner
- Miles Driven

Implement functions to:

- Get car information
- Get original car price
- Calculate/display current car price
- Display complete car information

This section demonstrates object-oriented programming concepts such as classes, constructors, properties, and member functions.

### 1.11 Operator Overloading and Matrix Operations
Understand operator overloading in Kotlin and implement a `Matrix` class.

The class should support:

- Matrix Addition
- Matrix Subtraction
- Matrix Multiplication

The `toString()` function should also be overloaded to provide customized matrix output.

Example operator concepts:

```kotlin
operator fun plus(other: Matrix): Matrix
operator fun minus(other: Matrix): Matrix
operator fun times(other: Matrix): Matrix
```

## Concepts Covered

| No. | Concept |
|---|---|
| 1 | Variables and Data Types |
| 2 | Type Conversion |
| 3 | Input and Output |
| 4 | Conditional Expressions |
| 5 | `when` Expression |
| 6 | User-Defined Functions |
| 7 | Recursion |
| 8 | Arrays and Array Operations |
| 9 | Loops and Ranges |
| 10 | ArrayList |
| 11 | Classes and Constructors |
| 12 | Object-Oriented Programming |
| 13 | Operator Overloading |
| 14 | Matrix Operations |

## Requirements

- Kotlin compiler / Kotlin SDK
- IntelliJ IDEA or Android Studio
- Basic knowledge of Kotlin syntax
- JDK installed and configured

## How to Run

1. Open the project in IntelliJ IDEA or Android Studio.
2. Create Kotlin source files for the practical programs.
3. Copy the required program into the Kotlin file.
4. Compile and run the program.
5. Enter the required input when prompted.
6. Verify the output shown in the console.

## Learning Outcomes

After completing this practical, the student will be able to:

- Declare and use different Kotlin data types.
- Perform type conversion.
- Accept input and display formatted output.
- Use conditional statements and `when` expressions.
- Create and call user-defined functions.
- Implement recursive solutions.
- Work with arrays and ArrayLists.
- Use different Kotlin loops and ranges.
- Implement basic sorting algorithms.
- Create classes and constructors.
- Understand basic object-oriented programming.
- Implement operator overloading.
- Perform basic matrix operations using classes.

## Conclusion

Practical-1 provides a foundation in Kotlin programming by covering basic syntax, data types, input/output, control flow, functions, recursion, arrays, collections, classes, constructors, operator overloading, and matrix operations. These concepts form the basis for developing more advanced Kotlin applications.
