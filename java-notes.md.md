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

If you want to use **float**, you will have to cast:

`float f = (float) 4.5;` 

or

`float f = 4.5f;`

> **String** is not a primitive. It's a real type, but Java has special treatment for String.

    // Create a string with a constructor
    String s1 = new String("Who let the dogs out?"); // String object stored in heap memory
    // Just using "" creates a string, so no need to write it the previous way.
    String s2 = "Who who who who!";                   // String literal stored in String pool
    // Java defined the operator + on strings to concatenate:
    String s3 = s1 + s2;

# Conditionals

    int a = 4;
    int result = a == 4 ? 1 : 8;

    // result will be 1
    // This is equivalent to
    int result;

    if (a == 4) {
        result = 1;
    } else {
        result = 8;
    }

> The operator == works a bit different on objects than on primitives. When we are using objects and want to check if they are equal, the operator == will say if they are the same, if you want to check if they are logically equal, you should use the equals method on the object. For example:

    String a = new String("Wow");
    String b = new String("Wow");
    String sameA = a;

    boolean r1 = a == b;      // This is false, since a and b are not the same object
    boolean r2 = a.equals(b); // This is true, since a and b are logically equals
    boolean r3 = a == sameA;  // This is true, since a and sameA are really the same object

# Arrays

> Arrays in Java are also objects. They need to be declared and then created. In order to declare a variable that will hold an array of integers, we use the following syntax:

`int[] arr;`

> Notice there is no size, since we didn't create the array yet.

`arr = new int[10];`

To print an array:

    for (int i=0; i < arr.length; i++) {
        System.out.println(arr[i]);
    }

# Loops

>There are two kind of loops in Java, for and while.

## For

`for (int i = 0; i < 3; i++) {}`

## While

`while (condition) {}`

> If we want the loop to always run at least one, we can use do-while

    do {
    
    } while(condition);

## Foreach

    int[] arr = {2, 0, 1, 3};
    for (int el : arr) {
        System.out.println(el);
    }

is equivalent to 

    int[] arr = {1, 9, 9, 5};
    for (int i = 0; i < arr.length; i++) {
        int el = arr[i];
        System.out.println(el);
    }

## break and continue

**break** - causes the loop to stop and go immediately to the next statement after the loop

**continue** - stops the current iteration and starts the next iteration

# Functions

Example method/function

    public class Main {
        public static void foo() {
            // Do something here
        }
    }

> `foo` is a method we defined in class Main.
> `static` means this method belongs to the class Main and not to a specific instance of Main. Which means we can call the method from a different class like that Main.foo().
> `void` means this method doesn't return a value. Methods can return a single value in Java and it has to be defined in the method declaration. However, you can use return by itself to exit the method.

## Arguments

...

## Non static methods

> Non static methods in Java are used more than static methods. Those methods can only be run on objects and not on the whole class.
> Non static methods can access and alter the field of the object.
> **Static methods belong to a class while non-static methods belong to objects**

# Objects

> Everything in Java is within classes and objects. Java objects hold a state. States are variables which are saved together within an object. We call them fields or member variables.

**All classes that don't explicitly define a constructor has a default constructor that does nothing.**

To define your own constructor:

    class Point {
        int x;
        int y;
    
        Point(int x, int y) {
            this.x = x;
            this.y = y;
        }
    }

To define more than one constructor:
    class Point {
        int x;
        int y;
    
        Point() {
            this(0, 0);
        }
    
        Point(int x, int y) {
            this.x = x;
            this.y = y;
        }
    }

> Notice the usage of the **this** keyword here. We can use it within a constructor to call a different constructor (in order to avoid code duplication). It can only be the first line within the constructor.

## Methods
    class Point {
        ... // Our code previously
        void printPoint() {
            System.out.println("(" + x + "," + y + ")");
        }
    
        Point center(Point other) {
            // Returns the center between this point the other point
            // Notice we are using integer, we wan't get an accurate value
            return new Point((x + other.x) / 2, (y + other.y) / 2);
        }
    }

## Public and Private
> When using the keyword **private** before a variable or a method, it means only the class itself can access the variable or method, when we're using **public** it means everybody can access it. 