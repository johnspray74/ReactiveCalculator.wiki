# Pre-requisites for understanding ReactiveCalculator code.

Let's assume you have cloned the ReactiveCalculator repository and you are able to run the calculator in Visual Studio.

Now you want to know where to start to understand or modify the code.

## A brief introduction to ALA

ReactiveCalculator is written in C# using ALA (Abstraction Layered Architecture).

There is a book sized website about ALA (https://abstractionlayeredarchitecture.com)

But you don't need to read the book. We can describe the ReactiveCalculator code structure right now.

## Code structure

ReactiveCalculator is built from several generic components called DomainAbstractions. Think of them like little integrated circuits that can be wired together. All these components are in a folder called DomainAbstractions. Instances of these domain abstractions are wired together in a diagram to make a working calculator. Unfortunately we don't yet have good tools for doing these kinds of diagrams. It is currently in development. So in the meantime we use Xmind and a few conventions.

## Xmind

The only reason we use Xmind is that it lays itself out as you add nodes. This is such an important behaviour of the tool, that we put up with the disadvantages. It allows you to just concentrate on creating the calculator without also having to worry about laying it out manually.

The Xmind diagram needs to conform to some conventions to allow the automatic generate of wiring code. These conventions are documented here. [Xmind diagram conventions](https://github.com/john-spray/ReactiveCalculator/wiki/Xmind-diagram-conventions).

If you had a simple diagram with two instances of types A and B wired together, the generated code looks pretty much like this:

    new A().WireTo(new B());

There will be one line of code like that for every wire in the diagram.
So there is nothing mysterious about the code it generates.
What the WireTo method does is a little bit magic though:

## WireTo()

A and B are plain old C# classes.

Let's say A has a line inside it:

    private ISomeInterface output;

And B implements ISomeInterface.

What the line of code above actually achieves (via reflection in the WireTo method) is:

    new A().output = (ISomeInterface) new B();

Ok so that's pretty much all that WireTo() does. It is an extension method that can work on any type of object. Oh it can wire up lists of Interfaces as well. You may be thinking that the field "output" is private. It's private so that output cannot be touched by anything other than WireTo(). That's just how you set up two classes so that they can be wired together.

Of course we don't use ISomeInterface, that was just a dummy interface to discuss the operation of WireTo(). 

## Interfaces

We use a small number of very useful interfaces for wiring together instances of abstractions (objects) such as IDataFlow<T>. IDataFlow<T>, as its name suggests, allows data to be sent from object to object. It is a "dataflow" programming paradigm. All the interfaces we use are in the ProgrammignParadigms folder. Another important interface is IUI, which allows you to express the User interface layout. If you look at the Xmind diagrams, you will see both IUI and IDataFlow lines between the objects to build a calculator.

## Layers

ALA uses layers of abstractions. These are the layers:

    Application
    DomainAbstractions
    Programming paradigms
    Library

The layers become more abstract (more widely reusable) as you go down. 
Dependencies are only allowed to go down the layers, not across or up.

The Application layer has the application (the diagram) that instantiates and wires Domain Abstractions.
DomainAbstractions use the interfaces in the ProgrammingParadigms layer.
The library layer is where the WireTo() extension method resides.

## Generation of code from Xmind diagrams

There are several Xmind diagrams for different versions of the calculator as it developed. They are all in the Application folder. You can start with the simpler ones and see how the project developed. All the diagrams use the same set of DomainAbstractions.

The generated code goes into Application.cs in the Application folder in a specially marked section. There is a section for each Xmind diagram version.
To change from one diagram to another, just specify which diagram you want in the code generation tool, and uncomment the relevant function call in Application.cs. 

## Code generation tool

The Xmind diagram is compiled into code using a tool called XMindParser. It is a portable exe. When you run it, you just browse to the Xmind diagram file you want, and browse to the .CS file you want the generated code to go into. In our case, we have one diagram that has its generated code into Application.cs, and one diagram which has its code go into CalculatorRow.cs.

To get the tool, click on 'release' on the main ReactiveCalculator page of Github or click on this link:

https://github.com/john-spray/ReactiveCalculator/releases

Click "Download the XMindParser here" to download it. Save it anywhere on your computer. 
In a Windows Explorer window, unzip it so that the tool's executable is ready to use.

## The abstractions

ALA is designed to make it really clear what you need to know to read code. Basically you learn what the abstractions do at a conceptual level, not how they work. Good abstractions should be easy to learn. Since we want to understand the Application (the diagrams), we need to know the abstractions they  use. Most of them are in the Domain Abstractions, so we will start there.

### Domain Abstractions

Domain Abstractions have 'ports'. Ports are implemented either as private field of some interface, or an implementation of some interface - exactly what we described in the WireTo() section above. WireTo() is therefore said to wire up ports.

Understanding a domain abstraction means having a brief discussion of what it does, and understand its ports.
 
A class that implements a port with a private field is called the "A side". A class that implements a port by implementing its interface type is called the "B side". "A sides" must be wired to "B sides". If the interface is IDataFLow, the A side sends the data and the B side receives the data.

To see all the domain abstractions and all their ports, open template.xmind, which is in the Application\Reference folder. The Abstractions themselves are the blue nodes. The other nodes are the ports. Unfortunately Xmind limits us to putting 1 port on the left and the rest on the right. So we use < and > signs to indicate the direction of dataflow for the IDataFlow interface. Generally the < and > signs indicate the "A side" to "B side" direction.

This template.xmind is useful, because you can copy an abstraction from it and paste it into your application's Xmind diagram. All the ports will also be copied.

Unfortunately the descriptions of the abstractions are not in templates.xmind, which they should be. This is being addressed in the new tool. So we will give them here.

##### TextBox

Fits somewhere in the UI. When the user enters text into it, it comes out the output port which is an IDataFlow<string>.

##### Text

Fits somewhere in the UI. Displays text. When data arrives at its input port, the data is displayed.

##### Formula

Has an input port that receives a string which can be a formula like (2+3)*4 or Sin(42.0). The result of the formula comes out on a part called output which is an IDataFlow<double>. 

The formula can be a lambda expression like (a,b)=>a+2*b. The lambda expression will be evaluated. The value for the first argument of the expression comes from an input port called operands, which is a list of IDataFlow<double>. The value for the second argument comes from the second operand in the list, etc. There can be any number of arguments and corresponding operands. The formula in the lambda expression is currently limited to using a maximum of six of the arguments. I need to fix this.

##### Concatenate

Has a port called inputs which are IDataFlow<string>. Has a configuration called Separator. Concatenates all the input strings, separating them with the separator string. The result comes out the output port, which is an IDataFlow<string>.

##### MainWindow

The outer window for an application UI. has a port called children of type IUI. 

##### Horizontal

Arranges its children horizontally. Has a pot called children and a port called parent. The parent should be wired to another UI abstraction instance such MainWindow.

##### vertical

Same as Horizontal except for one difference. I wonder if you can guess what the difference is.

##### StringFormat

Has a configured format string which is output on a part called output which has type IDataFlow<string>. If there are curly braces in the format string, they are substituted with strings from the inputs port. Has a port called inputs, to which can be wired multiple inputs of type IDatFlow<string>. Also has a port called input that can only have one thing wired to it. "{0}" in the format string is substituted with the string on port input. "{1}", and so on are substituted with input strings coming in on port inputs.




### Programming Paradigms





