> :information_source: This guide assumes prior programming knowledge in languages like Javascript or Python!
> ⚠️: This guide is incomplete!

# Java

Java is an Object Oriented Programming language, and is by far the most popular / widely used language in FRC. This following guide will both introduce you to Java as a language, and important tools and concepts native to the Java language! This specific guide is targeted towards Core 9 students, and can also help you prepare for the AP CS A exam!

Section 0: Setting up Java and other tools
- Installing Java
- Installing VSCode
- Installing Git

Section 1: the basics
- Hello World and formatting a java program
- Types and Variables
- Functions
- For and while loops
- Arrays

Section 2: OOP
- What is Object Oriented Programming?
- Classes in Java


## Section 3: advanced topics
- Hello World
- Types
- Variables
- Functions

## Section 4: More
- Hello World
- Types
- Variables
- Functions








# Section 1:

## Hello World and formatting a java program:

When you start learning a programming Language, it feels habitual to start off by creating a simple Hello World program. 

Here is what a Hello World program looks like in Java
```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

Wow- That's a lot! Lets break it down line by line.

```Java
public class Main {}
```
In Java, all code written must live in a class that shares the same name as the file name. For now, we can ignore this, and just keep our code contained in the class. 

 ```Java
public static void main(String[] args) {...}
```
This is our main function; our entry point into the program. This is where our function will start whenever we run the program. We won't go into detail on what each term means this line, but all you need to know is that this function can be called from anywhere with multiple strings as arguments, and will return nothing.
> ⚠️ It's important to denote the difference between the name ```Main``` and ```main``` here. **```Main``` is our class name**, while ```the function is main```. Naming the function Main will do something different, and will be explained in section 2!

Finally,
```Java
System.out.println("Hello, World!");
```

This is a print statement in Java. Java overall is a super wordy language. Printing is an essential part of debugging programs, so it's highly recommend you get familiar with using this call! Unlike in JS, every line must end with a semicolon. 

> ℹ️ (In VSCode)[https://code.visualstudio.com/docs/java/java-editing#_code-snippets], writing ```sysout``` or ```sout``` is a shorthand for System.out.println();

Nice! You've written your first Java program! Now lets go into more detail on differences between Java and JS

## Types and Variables
Java treats types much differently than JS, pythons, and other similar languages.

In Javascript, you'd expect variables to be written like this!
```javascript
var x = 1; // a number!
let y = "hello!"; // here is a string!

// this is a valid statement
x = y; 
```

The same code in java looks like this:
```Java
int number = 10;
String hello = "Hello";

// This following line does not work
number = hello; 
```
Pretty different, right? This is because Java is a statically typed language, while Javascript is a dynamically typed language. This means when defining a variable in Java, you must define the variable's type before initializing it. Trying to change the type by simply redeclaring the variable as a different type isn't possible!

The main types used in Java are as follows
```Java
int wholeNumber = 1; // a whole number. 
boolean trueFalse = true; // true or false statement. can only be true or false.

// decimals
float decimal = 3.141f; // shorter
double bigDecimal = 3.222222222222222222222222222222f; // longer
char letterA = "A"; // a single character
String hello = "Hello"; // a collection of characters
```
> ℹ️ Comments can be written by using ```//```

These types are essential to the most basic java programs!
While you usually can't convert one type to another, there is another way

### Type casting

> ⚠️ TODO!

## Functions 

Lets look at a JS function vs a Java function

```js
function addNumbers(x, y) {
    return x + y;
}
```

And here is our java implementation 

```js
int addNumbers(int x, int y) {
    return x + y;
}
```

In java, variables **and** return types are required in a function. this can be sort of a problem sometimes! 

This often won't be a problem in java, but lets say we want to add 2 floats! oh no! While we can typecast our integers to floats, this function will always return an integer in it's current state. 
> ℹ️ Java will automatically type your floats to ints in this senario if the next part is not an option! If you were to do this same in C or C++, you would have to typecast here! 

Overloading functions allows us to add multiple functions with the same name, but with different parameters, and different return types.

```java
// put your ints here!
int addNumbers(int x, int y) {
    return x + y;
}

// floats ! ! !
float addNumbers(float x, float y) {
    return x + y;
}
``` 
> ⚠️ You can **not** overload a function if they share the same variable parameters. Returns types can differ, however overloads will always need different variable params

Functions are very important in any language, so it's key that you understand them

## loops

For and while loops are very similar to the JS (and C) implementation!

The main difference here is explcitily typing stuff as ints / floats, and do while finally!
Im not gonna talk about do while finally. dont use it, that's the moral of the story. i'll expand here at some point. we don't use them much though in robotics code


## Arrays

Arrays in java are **very** different than arrays in Java script

In javascript, arrays store data dynamically. _What does that mean..?_

That means Javascript can store any form of data and be any size in it's arrays! Java is a statically typed language, so arrays work completly different

```java
int myCoolArray[5] = {1, 2, 3, 4, 5}; // ewww C style arrays :/
```

In java, arrays **must** be created with a fixed type and a fixed size. I won't go into specifics but this is an easy way of storing data. If you're curious about creating arrays of dynamic size, please checkout this section about data structures! 