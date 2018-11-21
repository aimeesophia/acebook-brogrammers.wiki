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
	Console.WriteLine("Hello" + User + "! Your number is" + Number);
}
```

# Flow Control

## If/else statements

## Switches/cases

## Loops

# Data Types

# Variable declaration

# Operators

# Idioms
The c# way of doing things

# Debugging

# Interface



