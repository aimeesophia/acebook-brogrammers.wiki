# C#
C# is designed to be a simple, modern, general-purpose, object-oriented programming language, borrowing key concepts from several other languages, most notably Java.

C# could theoretically be compiled to machine code, but in real life, it's always used in combination with the .NET framework. Therefore, applications written in C#, requires the .NET framework to be installed on the computer running the application. While the .NET framework makes it possible to use a wide range of languages, C# is sometimes referred to as THE .NET language, perhaps because it was designed together with the framework.

C# is an Object Oriented language and does not offer global variables or functions. Everything is wrapped in classes, even simple types like int and string, which inherit from the System.Object class.

# Visual Studio Community
Visual Studio is the professional IDE (Integrated Development Environment) of choice for many .NET developers. It's created by Microsoft, who also makes the .NET framework as well as the C# programming language


# .Net framework
The .NET framework is a software development framework from Microsoft. It provides a controlled programming environment where software can be developed, installed and executed on Windows-based operating systems.

# ASP.NET
ASP.NET is part of the .Net platform and can be written in C#, Visual Basic.Net, JavaScript, or J# (but are most common in C#). .Net is a framework, and ASP.NET is a web application development technology which is built on the .Net framework.

It is essentially a technology that enables computer code to be executed by an Internet server. So when a browser requests an ASP.NET file, the ASP engine reads the file, executes the code in the file, and returns the result to the browser. It also helps you to build web applications with a minimum amount of coding (it provides a lot of the basics for you).

It is a web development platform, providing a programming model, comprehensive software infrastructure and various services for building web applications. It uses HTTP commands and policies to set a browser-to-server bilateral (two-way) communication and cooperation.

It is the successor to Microsoft's Active Server Pages (ASP) technology (also known as Classic ASP).

There are different application frameworks with different models, and allow users to access classes in each framework.

ASP.NET Core merges ASP.NET MVC, ASP.NET Web API, and ASP.NET Web Pages into one application frameworks.

# MVC architecture + pipeline

# MVC 5

# Request and response cycle

# Interfaces and Mocks
Interfaces are similar to classes however they have no functional code, they are merely declarations of expected code for the classes which inherit from them. Essentially they are a method of forcing implementation. Any class that inherits from an interface must declare all members that have been declared in the interface or an error will be thrown during compilation, see example below:

```
using System; 
Public interface IAnimal {
	//interface members
	eat()	
	sleep()
}
​
Public class Pet : IAnimal {
	//The pet class will have to implement the eat and sleep methods or an error will be thrown
}
```

# Runtime
Runtime describes software/instructions that are executed _while_ a program is running (especially the instructions that you have not explicitly written yourself, but are necessary for code to be executed).

So these are the four generic stages of code from start to finish:
1. Source code (written by the developer).
2. Intermediate code (kind of a half-way stage between the source code and the machine code)
3. Machine code (the code that a computer can actually understand, usually consisting of binary or hexadecimal instructions)
4. Microcode (the underlying implementation of the machine code instructions, dependant on processors)

Compile time usually refers to the stage between 1. and 2. above (source code and intermediate code)
Runtime typically refers to the translation of intermediate code to machine code.

These terms are usually used to refer to different types of errors, which happen at different points in the codes' execution. A compile time error is usually a problem such as incorrect syntax or a missing file reference that prevents the program from successfully compiling. A compile time error usually indicates what line of the source code is causing the problem. A runtime error usually refers to bugs that occur while the program is running, such as features that don't work, unexpected program behaviour, or program crashes.

# Middleware Components

Middleware are C# classes that are responsible for handling request and response between the web server and the application responsible for returning HTML. In ASP.NET Core, middleware is the software responsible for serving up CSS, HTML and images.

MvcMiddleware is used in ASP.NET Core to generate HTML and API responses. It typically receives a request, generates a response, and then sends it to the user.

The process of a piece of middleware calling another piece of middleware that calls another piece of middleware is called a pipeline.

The most common use of middleware is for things that need to occur with every request, i.e. logging requests, setting the language.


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