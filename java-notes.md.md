[learnjavaonline.org](https://www.learnjavaonline.org/en/Welcome)

# Hello, World!

> Java is an object oriented language (OOP). 
Java objects are part of so-called "Java classes".

> In Java, every line of code that can actually run needs to be inside a class. 

`public` - *any other class can access it*

> when we declare a public class, we must declare it inside a file with the same name (Main.java for `public class Main {`), 
otherwise we'll get an error when compiling.

`public static void main(String[] args) {` 
 > This is the entry point of our Java program. 
 The main method has to have this exact signature in order to be able to run our program.
 - `public` - any other class can access it
 - `static` - means you can run this method without creating an instance of `Main`
 - `void` - means that this method doesn't return any value
 - `main` is the name of the method
 
 `System.out.println("This will be printed");`
 - `System` - a pre-defined class that Java provides us and it holds some useful methods and variables
 - `out` - static variable within System that represents the output of your program (stdout)
 - `println` - method of out that can be used to print a line

# Variables and Types

> Although Java is object oriented, not all types are objects. It is built on top of basic variable types called primitives.

List of primitives in Java
- **byte** (number, 1 byte)
- **short** (number, 2 bytes)
- **int** (number, 4 bytes)
- **long** (number, 8 bytes)
- **float** (float number, 4 bytes)
- **double** (float number, 8 bytes)
- **char** (a character, 2 bytes)
- **boolean** (true or false, 1 byte)

> Java is a strong typed language, which means variables need to be defined before we use them.

    int myNumber;
    myNumber = 5;

or

`int myNumber = 5;`

