Welcome to the Script-4 wiki!


# If you enter this script you will get started

`public class Main {`
  `public static void main(String[] args) {`
    `System.out.println("Hello World");`
  `}`
`}`



# The main Method

`public static void main(String[] args)`


# System.out.println()

`public static void main(String[] args) {
  System.out.println("Hello World");
}`

# Print Text

`System.out.println("Hello World!");`

# You can add as many println() methods as you want. Note that it will add a new line for each method:

`System.out.println("Hello World!");`
`System.out.println("I am learning Java.");`
`System.out.println("It is awesome!");`

# Double Quotes
# When you are working with text, it must be wrapped inside double quotations marks "".

# If you forget the double quotes, an error occurs:


`System.out.println("This sentence will work!");`


# The Print() Method
# There is also a print() method, which is similar to println().

# The only difference is that it does not insert a new line at the end of the output:

`System.out.print("Hello World! ");`
`System.out.print("I will print on the same line.");`


# Print Numbers
# You can also use the println() method to print numbers.

# However, unlike text, we don't put numbers inside double quotes:


`System.out.println(3);`
`System.out.println(358);`
`System.out.println(50000);`


# You can also perform mathematical calculations inside the println() method:

`System.out.println(3 + 3);`


`System.out.println(2 * 5);`

# Java Comments
# Comments can be used to explain Java code, and to make it more readable. It can also be used to prevent execution when testing alternative code.

# Single-line Comments
# Single-line comments start with two forward slashes (//).

# Any text between // and the end of the line is ignored by Java (will not be executed).

# This example uses a single-line comment before a line of code:

`// This is a comment`
`System.out.println("Hello World");`

# This example uses a single-line comment at the end of a line of code:

`System.out.println("Hello World"); // This is a comment`


# Java Multi-line Comments
# Multi-line comments start with /* and ends with */.

# Any text between /* and */ will be ignored by Java.

# This example uses a multi-line comment (a comment block) to explain the code:

`/* The code below will print the words Hello World`
`to the screen, and it is amazing */`
`System.out.println("Hello World");`


# Java Variables
# Variables are containers for storing data values.

# In Java, there are different types of variables, for example:

# String - stores text, such as "Hello". String values are surrounded by double quotes
# int - stores integers (whole numbers), without decimals, such as 123 or -123
# float - stores floating point numbers, with decimals, such as 19.99 or -19.99
# char - stores single characters, such as 'a' or 'B'. Char values are surrounded by single quotes
# boolean - stores values with two states: true or false


`type variableName = value;`


Where type is one of Java's types (such as int or String), and variableName is the name of the variable (such as x or name). The equal sign is used to assign values to the variable.

To create a variable that should store text, look at the following example:


`String name = "John";`
`System.out.println(name);`


To create a variable that should store a number, look at the following example:

Create a variable called myNum of type int and assign it the value 15:_

`int myNum = 15;`
`System.out.println(myNum);`


You can also declare a variable without assigning the value, and assign the value later:

`int myNum;`
`myNum = 15;`
`System.out.println(myNum);`


Note that if you assign a new value to an existing variable, it will overwrite the previous value:

Change the value of myNum from 15 to 20:

`int myNum = 15;`
`myNum = 20;  // myNum is now 20`
`System.out.println(myNum);`

# Final Variables
If you don't want others (or yourself) to overwrite existing values, use the final keyword (this will declare the variable as "final" or "constant", which means unchangeable and read-only):

`final int myNum = 15;`
`myNum = 20;  // will generate an error: cannot assign a value to a final variable`


# Other Types
A demonstration of how to declare variables of other types:

`int myNum = 5;`
`float myFloatNum = 5.99f;`
`char myLetter = 'D';`
`boolean myBool = true;`
`String myText = "Hello";`

# Display Variables
The println() method is often used to display variables.

To combine both text and a variable, use the + character:

`String name = "John";`
`System.out.println("Hello " + name);`


You can also use the + character to add a variable to another variable:

`String firstName = "John ";`
`String lastName = "Doe";`
`String fullName = firstName + lastName;`
`System.out.println(fullName);`


For numeric values, the + character works as a mathematical [operator](https://www.w3schools.com/java/java_operators.asp) (notice that we use int (integer) variables here):

`int x = 5;`
`int y = 6;`
`System.out.println(x + y); // Print the value of x + y`

From the example above, you can expect:

x stores the value 5
y stores the value 6
Then we use the println() method to display the value of x + y, which is 11


# java Declare Multiple Variables

Declare Many Variables
To declare more than one variable of the same type, you can use a comma-separated list:

Instead of writing:

`int x = 5;`
`int y = 6;`
`int z = 50;`
`System.out.println(x + y + z);`

You can simply write:

`int x = 5, y = 6, z = 50;`
`System.out.println(x + y + z);`

One Value to Multiple Variables
You can also assign the same value to multiple variables in one line:

`int x, y, z;`
`x = y = z = 50;`
`System.out.println(x + y + z);`


# Java Identifiers

Identifiers
All Java variables must be identified with unique names.

These unique names are called identifiers.

Identifiers can be short names (like x and y) or more descriptive names (age, sum, totalVolume).

Note: It is recommended to use descriptive names in order to create understandable and maintainable code:

`// Good`
`int minutesPerHour = 60;`

`// OK, but not so easy to understand what m actually is`
`int m = 60;`

# The general rules for naming variables are:

`Names can contain letters, digits, underscores, and dollar signs`
`Names must begin with a letter`
`Names should start with a lowercase letter and it cannot contain whitespace`
`Names can also begin with $ and _ (but we will not use it in this tutorial)`
`Names are case sensitive ("myVar" and "myvar" are different variables)`
`Reserved words (like Java keywords, such as int or boolean) cannot be used as names`


# Java Data Types

As explained in the previous chapter, a [variable](https://www.w3schools.com/java/java_variables.asp) in Java must be a specified data type:

`int myNum = 5;               // Integer (whole number)`
`float myFloatNum = 5.99f;    // Floating point number`
`char myLetter = 'D';         // Character`
`boolean myBool = true;       // Boolean`
`String myText = "Hello";     // String`


Data types are divided into two groups:

Primitive data types - includes byte, short, int, long, float, double, boolean and char
Non-primitive data types - such as [String](https://www.w3schools.com/java/java_strings.asp), [Arrays](https://www.w3schools.com/java/java_arrays.asp) and [Classes](https://www.w3schools.com/java/java_classes.asp) (you will learn more about these in a later chapter)



# Java Numbers

# Numbers

Primitive number types are divided into two groups:

Integer types stores whole numbers, positive or negative (such as 123 or -456), without decimals. Valid types are byte, short, int and long. Which type you should use, depends on the numeric value.

Floating point types represents numbers with a fractional part, containing one or more decimals. There are two types: `float and double`.


Even though there are many numeric types in Java, the most used for numbers are int (for whole numbers) and double (for floating point numbers). However, we will describe them all as you continue to read.

# Integer Types

Byte

The byte data type can store whole numbers from -128 to 127. This can be used instead of int or other integer types to save memory when you are certain that the value will be within -128 and 127:

`byte myNum = 100;`
`System.out.println(myNum);`

# Short
The short data type can store whole numbers from -32768 to 32767:

`short myNum = 5000;`
`System.out.println(myNum);`


# Int
The int data type can store whole numbers from -2147483648 to 2147483647. In general, and in our tutorial, the int data type is the preferred data type when we create variables with a numeric value.

`int myNum = 100000;`
`System.out.println(myNum);`

# Long
The long data type can store whole numbers from -9223372036854775808 to 9223372036854775807. This is used when int is not large enough to store the value. Note that you should end the value with an "L":

`long myNum = 15000000000L;`
`System.out.println(myNum);`

# Floating Point Types
You should use a floating point type whenever you need a number with a decimal, such as 9.99 or 3.14515.

The **_float_** and _**double **_data types can store fractional numbers. Note that you should end the value with an "f" for floats and "d" for doubles:

# Float Example
`float myNum = 5.75f;`
`System.out.println(myNum);`

# double example

`double myNum = 19.99d;`
`System.out.println(myNum);`


**Note**
Use float or double?

The precision of a floating point value indicates how many digits the value can have after the decimal point. The precision of float is only six or seven decimal digits, while double variables have a precision of about 15 digits. Therefore it is safer to use double for most calculations.

# Scientific Numbers
A floating point number can also be a scientific number with an "e" to indicate the power of 10:

`float f1 = 35e3f;`
`double d1 = 12E4d;`
`System.out.println(f1);`
`System.out.println(d1);`

# Java Boolean Data Types

# Boolean Types
Very often in programming, you will need a data type that can only have one of two values, like:

YES / NO
ON / OFF
TRUE / FALSE
For this, Java has a boolean data type, which can only take the values true or false:



`boolean isJavaFun = true;`
`boolean isFishTasty = false;`
`System.out.println(isJavaFun);     // Outputs true`
`System.out.println(isFishTasty);   // Outputs false`


# Java Characters

Characters
The char data type is used to store a single character. The character must be surrounded by single quotes, like 'A' or 'c':

`char myGrade = 'B';`
`System.out.println(myGrade);`

Alternatively, if you are familiar with ASCII values, you can use those to display certain characters:

`char myVar1 = 65, myVar2 = 66, myVar3 = 67;`
`System.out.println(myVar1);`
`System.out.println(myVar2);`
`System.out.println(myVar3);`

# Strings
The String data type is used to store a sequence of characters (text). String values must be surrounded by double quotes:

`String greeting = "Hello World";`
`System.out.println(greeting);`

# Java Non-Primitive Data Types

Non-Primitive Data Types
Non-primitive data types are called reference types because they refer to objects.

The main difference between primitive and non-primitive data types are:

Primitive types are predefined (already defined) in Java. Non-primitive types are created by the programmer and is not defined by Java (except for String).
Non-primitive types can be used to call methods to perform certain operations, while primitive types cannot.
A primitive type has always a value, while non-primitive types can be null.
A primitive type starts with a lowercase letter, while non-primitive types starts with an uppercase letter.
Examples of non-primitive types are [Strings](https://www.w3schools.com/java/java_strings.asp), [Arrays](https://www.w3schools.com/java/java_arrays.asp), [Classes, ](https://www.w3schools.com/java/java_classes.asp)[Interface](https://www.w3schools.com/java/java_interface.asp), etc. You will learn more about these in a later chapter.

make a new project but keep the main class and the string
# Java Type Casting
Java Type Casting
Type casting is when you assign a value of one primitive data type to another type.

In Java, there are two types of casting:

Widening Casting (automatically) - converting a smaller type to a larger type size
byte -> short -> char -> int -> long -> float -> double

Narrowing Casting (manually) - converting a larger type to a smaller size type
double -> float -> long -> int -> char -> short -> byte

# Widening Casting
Widening casting is done automatically when passing a smaller size type to a larger size type:

`public class Main {`
  `public static void main(String[] args) {`
    `int myInt = 9;`
    `double myDouble = myInt; // Automatic casting: int to double`

    `System.out.println(myInt);      // Outputs 9`
    `System.out.println(myDouble);   // Outputs 9.0`
  `}`
`}`

# Narrowing Casting
Narrowing casting must be done manually by placing the type in parentheses in front of the value:

`public class Main {`
  `public static void main(String[] args) {`
    `double myDouble = 9.78d;`
    `int myInt = (int) myDouble; // Manual casting: double to int`

    `System.out.println(myDouble);   // Outputs 9.78`
    `System.out.println(myInt);      // Outputs 9`
  `}`
`}`