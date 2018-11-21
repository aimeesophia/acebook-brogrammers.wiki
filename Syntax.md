# Printing / Console.logging

WriteLine:
The WriteLine command writes whatever is passed in brackets following the command to the console. In the following example, 'Hello World' will be printed to the console.
```
using System;

class MainClass {
 public static void Main () {
   Console.WriteLine ("Hello World");
 }
}
```

ReadLine:
The ReadLine command tells a console application to wait for input from the user. When used, the console window will allow you to enter text. Press Enter to close it.

ReadLine is like gets in Ruby.

The ReadLine command is useful when printing to the conosle as without it the application would just end and close the window with the output before anyone could see it.


```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
                Console.WriteLine("Hello, world!");
                Console.ReadLine();
        }
    }
}

```

# Using
The using keyword imports a namespace, and a namespace is a collection of classes. Classes brings us some sort of functionality. In this case, 5 namespaces are imported for us, each containing lots of useful classes. For instance, we use the Console class, which is a part of the System namespace.

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
```

# Namespace
Namespaces appear to be like modules in JavaScript.

In the previous example, the namespace ConsoleApp1 is now the main namespace for this application, and new classes will be a part of it by default.

You can change this, and create classes in another namespace. In that case, you will have to import this new namespace to use it in your application, with the using statement, like any other namespace.


```
namespace ConsoleApp1
```

# Classes
Every line of code that actually does something is wrapped inside a class. In this case, the class is simply called Program:

```
class Program
```

Classes are declared by using the class keyword followed by a unique identifier, as shown in the following example:

```
public class Customer
{
   // Fields, properties, methods and events go here...
}
```
The class keyword is preceded by the access level.

Because public is used in this case, anyone can create instances of this class. The name of the class follows the class keyword.

The remainder of the definition is the class body, where the behaviour and data are defined. Fields, properties, methods, and events on a class are collectively referred to as class members.

# Functions/Methods

## public/private
'public' or 'private' sets the method access type. A method has to be explicitly defined as public or private when you create the method. 

## void
The 'void' keyword is used to create a method that does not return a value.

## static
Static is used to allow the method to be called without initialising a new instance of the class and is passed as a keyword after private or public when creating a method.

## Examples

```
public void MethodName()
{
	// Creates a method and does not return a value
}

private static void MethodName()
{
	// Creates a private method and does not return a value
}

// 'public' or 'private' sets the method access type
// 'static' is used to allow the method to be called without initialising a new instance of the class

public static void MethodName()
{
	// Creates a public method that can be called without initialising a new instance of the class
}

// Passing parameters
public static void WelcomeUser(string Name)
{
	Console.WriteLine(“Hello” + Name + “!”);
}

// When passing parameters, the data type is implicit
public static void WelcomeNumber(int Number)
{
	Console.WriteLine("Hello number" + Number + "!");
}

// Multiple parameters can be passed using commas
public static void WelcomeUserNumber(string Name, int Number)
{
	Console.WriteLine("Hello" + Name + "! Your number is" + Number);
}
```

# Flow Control

## If/else statements
If/else statements work very similarly to how they work in other languages. In the below example, 'Mel is awesome!' will be written to the console, as the condition in the 'if' section has been met (i.e. mel_is_awesome = true):
``` 
using System;

class MainClass {
 public static void Main () {
   bool mel_is_awesome = true;

   if (mel_is_awesome)
   {
       Console.WriteLine("Mel is awesome!");
   }
   else
   {
       Console.WriteLine("Mel is not awesome...");
   }
 }
}
```
If/else statements can be written without the else section, and you use `else if` to add additional clauses.

## Switches/cases
Providing the same functionality as an if/else statement, switch cases evaluate an expression and provide different outputs depending on the result. In the below example, 'Mel is the best' would be written to the console. 
```
using System;
public class SwitchCase
{
   public static void Main()
   {
      string mel = "the best";
      
      switch (mel)
      {
          case "the best":
              Console.WriteLine("Mel is the best");
              break;
          case "the worst":
              Console.WriteLine("Mel is the worst");
              break;
          default:
              Console.WriteLine("Mel rules!!");
              break;
      }
   }
}
```
`default` is optional, and would run only if none of the other `case` statements have been met. 

It is important to remember to add `break;` at the end of each `case` in order to end the statement.

## Loops

### While loop:

```
using System;

class whileLoopDemo
{
   public static void Main()
   {
       int x = 1;

       while (x <= 4)
       {
           Console.WriteLine("We love Mel");

           x++;
       }
   }
}
```

### For loop

```
using System;

class forLoopDemo
{
   public static void Main()
   {
       for (int x = 1; x <= 4; x++)
           Console.WriteLine("Mel is the best");
   }
}
```

### Do/while loop

A do/while loop sets the function to be run before it sets the condition to be met. As such, it will always run the code once before checking to see if the condition has been met. In the below example, 'All hail Mel!' will be written to the console once, despite x not being below 20 (as set in the `while` condition):

```
using System;

class dowhileloopDemo
{
   public static void Main()
   {
       int x = 21;
       do
       {
           Console.WriteLine("All hail Mel!");
           Console.WriteLine(x);
           x++;
       }
       while (x < 20);
   }
}
```
### Nested loops

```
using System;

class nestedLoops
{
   public static void Main()
   {
      for(int i = 2; i < 3; i++)
            for(int j = 1; j < i; j++)
                Console.WriteLine("THE ALMIGHTY MEL");
   }
}
```

### Foreach loop

```
using System;

class forEach
{
   public static void Main()
   {
     string[] arr1 = new string[] { "fabulous", "great", "brilliant" };

     foreach (string adj in arr1)
     {
       Console.WriteLine($"Mel is {adj}!");
     }

   }
}
```

# Data Types
A variable must be declared with the data type because C# is a strongly-typed language.

The data type tells the C# compiler what kind of value a variable can hold. C# includes many in-built data types for different kinds of data, e.g. String, number, float, decimal, etc.

# Variable declaration
Variables can be implicitly or explicitly typed. 

```
Syntax
modifier dataType variableName;
///modifier is optional e.g.. 'static'

///variables can be assigned values either separately or on declaration


modifier dataType variableName = value; 
//same line assignment

///implicitly typed variable
var variable2 = value;
```

The modifier (public, private) restricts or permits direct access to the variable with respect to its scope (class, method, etc.). Variables declared within a class are called fields.

Variables without a modifier are known as local variables, typically used within a method. They are temporary and only exist within the scope of the where its declared method.

dataType is the data type of the variable.

# Dictionaries
Dictionaries are collection of key value pairs and appear to be similar to a Hash in Ruby.

## Initialising empty dictionary:

```
IDictionary<int, string> dict = new Dictionary<int, string>();

//or

Dictionary<int, string> dict = new Dictionary<int, string>();
```
It is recommended to program to the interface rather than to the class. So, use `IDictionary<TKey, TValue>` type variable to initialise a dictionary object.

## Initialise a pre-populated dictionary

```
IDictionary<int, string> dict = new Dictionary<int, string>()
  {
      {1,"One"},
      {2, "Two"},
      {3,"Three"}
  };
```

## Add element to dictionary
Use the add method to add to a dictionary once it is declared:

```
IDictionary<int, string> dict = new Dictionary<int, string>();
dict.Add(1,"One");
dict.Add(2,"Two");
dict.Add(3,"Three");
```

The following is also valid:

```
dict.Add(new KeyValuePair<int, string>(1, "One"));
dict.Add(new KeyValuePair<int, string>(2, "Two"));
```

## Accessing dictionary elements
Dictionary elements can be accessed by many ways e.g. foreach, for loop or indexer.

Dictionary can be used like an array to access its individual elements. Specify key (not index) to get a value from a dictionary using indexer like an array:

```
Console.WriteLine(dict[1]); //returns One
Console.WriteLine(dict[2]); // returns Two
```

If you are not sure about the key then use the TryGetValue() method. The TryGetValue() method will return false if it could not found keys instead of throwing an exception.

```
if(dict.TryGetValue(4, out result))
{
    Console.WriteLine(result);
}
else
{
    Console.WriteLine("Could not find the specified key.");
}

## Removing dictionary elements
You can remove elements from a dictionary using the `Remove` method, referencing the key, as in the below example:
```
dict.Remove(1); // removes the item which has 1 as a key

# Operators

### Addition
```
x + y
```

### Subtraction
```
x - y
```

### Mulitplication
```
x * y
```

### Division
```
x / y
```

### Modulo
```
x % y
```

### Increment 
```
x++
```

### Decrement
```
x--
```
	
### Less Than
```
x < y
```

### More Than
```
x > y
```

### Less Than or Equal To
```
x <= y
```

### More Than or Equal To
```
x >= y
```

### Equal To
```
x == y
```

### Not Equal To
```
x != y
```

### AND
```
x & y
```

### OR
```
x | y
```

# Idioms
The c# way of doing things

# Debugging

**Print debugging**
Add Console.WriteLine(); to sections of the code to ensure that the code is performing as expected.
	
**Breakpoints**
Breakpoints mark a point in your code where execution will stop (execution will stop at the beginning of the line). Breakpoints can be added by clicking in the gutter on the left hand side of your code. Run the code as normal and when the breakpoint is reached you can view the values of the variables at the breakpoint by hovering over them.
	
**Local**
You can also view the current value of all variables in the Locals window at the bottom of the window. You can also change the value of any variable at a breakpoint by double-clicking on the value field.
	
**Watch**
You can specify which variables to watch in the Watch window at the bottom of the page. You can also change the value of any variable at a breakpoint by double-clicking on the value field.
	
**Step Over**
From the debug menu you can select "step over" or use the keyboard shortcut F10 (may be different for Macs) to run just the next line and stop again.
	
**Call Stack**
The call stack window shows the current hierarchy of called functions. E.g. function A calls function B which then calls function C.
	
**Immediate**
The immediate window allows you to execute custom lines of code within the current state (at the breakpoint) of the application. This is the equivalent of using the Console in Chrome Dev Tools.


# Interface
An interface contains definitions for a group of related functionalities that a class or a struct can implement. By using interfaces, you can, for example, include behavior from multiple sources in a class. That capability is important in C# because the language doesn't support multiple inheritance of classes. In addition, you must use an interface if you want to simulate inheritance for structs, because they can't actually inherit from another struct or class.

To define an interface, you use the keyword 'interface' and interface names begin with a capital I, as in the following example:
```
interface IEquatable<T>
{
    bool Equals(T obj);
}
```
