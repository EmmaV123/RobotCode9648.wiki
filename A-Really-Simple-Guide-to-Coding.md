If you're inexperienced in programming or unfamiliar with the Java language, this is the page for you!

# How To Code
The first and most important thing you should know is that computers do exactly what you tell them to, following the rules set by the compiler. If you tell them wrong or use bad syntax, it can produce errors and unexpected results. Programming in a nutshell is giving commands to a computer.

## Important Components of Code
These are some common kinds of "commands" you can tell a computer. These will be in Java, because that is what our robot uses.

### Variables

Variables are a way to assign values to names. The syntax for a variable in Java looks like:
type name = value;

Type is the type of variable you want it to be. It can be String, int, float, char, or boolean. Strings are text, like "Hello!". Ints are integers, and floats are decimals. Char is a single character, like "a". Booleans are either true or false.
### Arrays

Arrays are a list that contains variables. Defining one in Java might look like:

String[] fruits = {"apple", "banana", "orange", "lemon"};
### Math

You can tell the computer what to compute, and use that information for something. You can use + to add, - to subtract, * to multiply, and / to divide.
### Logic

Like math, you can compute logic. Logic statements include AND, OR, and NOT. In Java, they're represented by &&, ||, and ! respectively.
### Comments
This is for you, not the computer. Comments are a way for you and others to understand what your code does. Comments look like:
//this is a comment
### Methods

Methods are little bits of code that execute whenever they're called. A method in Java might look like:
public class Main {
  static void myMethod() {
    // hello!
  }
}
### Loops

Loops are pieces of code that execute as many times as you want. They look like this in Java:
for (int i = 0; i > 10; i++) {
  // hello!
}
This one runs until the variable i reaches 10, and increments i by 1 every time the code loops.
They can also look like:
for (String i : array) {
  // code block to be executed
}
This one runs the loop for every string in the array.

### Classes