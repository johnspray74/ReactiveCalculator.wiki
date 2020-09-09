# Pre-requisites for understanding ReactiveCalculator code.

Let's assume you have cloned the ReactiveCalculator repository. You have installed the Roslyn dependency in Visual Studio as instructed in the readme.md. And you are able to run the calculator.

Now you want to know where to start to understand or modify the code.

## A brief introduction to ALA

ReactiveCalculator is written in C# using ALA (Abstraction Layered Architecture).

There is a book sized website about ALA (https://abstractionlayeredarchitecture.com)

But you don't need to read the book. We will describe the resulting ReactiveCalculator structure here:

ReactiveCalculator is built from several generic components called DomainAbstractions. Think of them like little integrated circuits that can be wired together. All these components are in a folder called DomainAbstractions.

## Use of Xmind

These components are wired together by a diagram. A tool is in development to draw these diagrams and generate the code, but in the interim we use Xmind. The only reason we use Xmind is that it lays itself out. This is such an important behaviour of the tool to allow you to program in it, that we put up with the disadvantages.

The Xmind diagram needs to conform to some conventions if it is to be used to generate code. These conventions are documented here. [Xmind diagram conventions](https://github.com/john-spray/ReactiveCalculator/wiki/Xmind-diagram-conventions)

There are several Xmind diagrams for different versions of the calculator as it developed. You can start with the simpler ones and see how the project developed. All the diagrams use the same set of components.

The Xmind diagram is compiled into code using a tool called XMindParser. This generated code can be found the file Application.cs. It is in a marked section. You can clearly see the generated code. It has a lot of "WireTo" calls. There is a section for each Xmind diagram, although only one of them can be run at a time. Near the top of Application.cs, you can uncomment the function call for the one you want to run.

Click on 'release' on the main ReactiveCalculator page of Github or click on this link:

https://github.com/john-spray/ReactiveCalculator/releases

Click "Download the XMindParser here" to download it. Save it anywhere on your computer. 
In a Windows Explorer window, unzip it so that the tool's executable is ready to use.






## The abstractions
