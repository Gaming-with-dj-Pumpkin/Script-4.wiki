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

