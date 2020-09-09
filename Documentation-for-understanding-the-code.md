# Pre-requisites for understanding ReactiveCalculator code.

Let's assume you have cloned the ReactiveCalculator repository. You have installed the Roslyn dependency in Visual Studio as instructed in the readme.md. And you are able to run the calculator.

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

If you had a simple diagram with two nodes of types A and B wired together, the generated code looks pretty much like this:

    new A().WireTo(new B());

So there is nothing mysterious about the code it generates. What the WireTo method does is a little bit magic though.

## WireTo()

A and B are plain old C# classes.

Let's say A has a line inside it:

    private ISomeInterface output

And B implements ISomeInterface.

What line of code above actually does (via reflection in the WireTo method) is:

    new(A).output = (ISomeInterface) new(B);

Ok so that's pretty much all that WireTo() does. It is an extension method that can work on any type of object. Oh it can wire up lists of Interfaces as well. You may be thinking that the field "output" is private. It's private so that output cannot be touched by anything other than WireTo(). That's just how you set up two classes so that they can be wired together.

Of course we don't use ISomeInterface, that was just a dummy interface to discuss the operation of WireTo(). 

## Interfaces

We use a small number of very useful interfaces for wiring together instances of abstractions (objects) such as IDataFlow<T>. IDataFlow<T>, as its name suggests, allows data to be sent from object to object. It is a "dataflow" programming paradigm. All the interfaces we use are in the ProgrammignParadigms folder. Another important interface is IUI, which allows you to wire up the IUI layout. If you look at the Xmind diagrams, you will see both UI and data flows lines between the objects to build a calculator.

## Layers

ALA uses layers of abstractions. These are the layers:

    Application
    RequirementAbstractions
    DomainAbstractions
    Programming paradigms
    Library

The layers become more abstract (more widely reusable) as you go down. 
Dependencies are only allowed to go down the layers, not across or up.

The Application (the diagram) instantiates and wires Requirements Abstractions and Domain Abstractions.
Requirements Abstractions can also instantiate Domain Abstractions.
DomainAbstractions use the interfaces in ProgrammingParadigms (either a private field of the interface type, or implements the interface).
Anything can use the Library. The main thing in teh library is the WireTo() method.

















There are several Xmind diagrams for different versions of the calculator as it developed. You can start with the simpler ones and see how the project developed. All the diagrams use the same set of components.

The Xmind diagram is compiled into code using a tool called XMindParser. This generated code can be found the file Application.cs. It is in a marked section. You can clearly see the generated code. It has a lot of "WireTo" calls. There is a section for each Xmind diagram, although only one of them can be run at a time. Near the top of Application.cs, you can uncomment the function call for the one you want to run.

Click on 'release' on the main ReactiveCalculator page of Github or click on this link:

https://github.com/john-spray/ReactiveCalculator/releases

Click "Download the XMindParser here" to download it. Save it anywhere on your computer. 
In a Windows Explorer window, unzip it so that the tool's executable is ready to use.






## The abstractions
