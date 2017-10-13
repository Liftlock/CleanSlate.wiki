# Coding Standards

## Introduction

Almost all naming conventions, casing rules, and internal "code organization", etc., are spelled out in this document. But we didn't just want the "Style Guidelines" in our Coding Standards so you will also find a General Guidelines section that outlines the best practices and a few things to keep in mind as a Liftlock developer.

As with everything at Liftlock, If you feel that something is missing (or worse, wrong), speak up!

***

Like the Design Guidelines, you should treat this document as a set of standards that will help to ensure you're writing the best code possible (by best code, we really mean clear, readable, pragmatic, and maintainable). Even though the coding standards are for the developers and only seen internally, i.e. these standards generally do not effect the customers view of us like the Design Guidelines do, they are still a vital part of ensuring we will be able to maintain our code and keep what little sanity we have while doing so.

***

## Tabs & Indentation

Even with all the debates about Tabs vs. Spaces, the truth is still that a single Tab will generate a single character. The Default setting for VSCode using C# should be **Tab Size: 4.**

Please **DO NOT** use spaces to indent your code.

***

## Bracing

Open braces should always be at the end of the statement line that begins the block. Contents of the brace should be indented by 1 tab set to a size of 4. For example:
<br>**`conditional braces`**
``` 
if(someExpression) {
    DoSomething();
} else {
    DoSomethingElse(); 
}
```

<br>“case” statements should be indented from the switch statement like this:
<br>**`case / switch bracing`**
``` 
switch(someExpression) {
    case 0:
  	DoSomething();
        break;
    case 1: 
  	DoSomethingElse();
    	break;
    case 2: {
  	    int n = 1; 
  	    DoAnotherThing();
 	}
    	break; 
}
```

**Braces** should **never** be considered optional. Even for single statement blocks,
You should always use braces. This increases code readability and maintainability.
<br>**`Do`**
```
if(someExpression) {
	DoSomething();
} else {
	DoSomethignElse(); 
}
```
<br>**`Do NOT`**
```
if(someExpression)
	DoSomething(); 
```

## Commenting

Comments should be used to describe intent, logical flow and/or algorithmic overview. It is best when someone other than the codes author can understand the intended behaviour of a function or class and the general operation of the code by just looking at variable names and code comments.

### Documentation Comments ###

All files are required to have the following header comment block immediately following the "using" declarations.
<br>**`Header comment block`**
```
...

/* ************************************************************
 Name of Module for Project Name 
 Brief Description or purpose of Module
 Dependancies of Module (if any) 
  
 Copyright <YEAR> Liftlock Studios Inc. - All Rights Reserved
 Version: Major.Minor.Build.Patch 
 Coded By: FirstName LastName (email@address.com)
 Modified By: FirstName LastName (email@address.com)
 Last Update: Month Day Year <i.e. Feb 19 2016>
 Known Issues: BUG_ID (If Any)
************************************************************ */

... 
```
**When you modify a source file, you are expected to update this header comment block (Modified By: Last Update: / etc) Feel free to expand as needed for changes.**

***

### Comment Style

Aside from comment blocks (top of file & outlining specific structures, classes or methods) all other comments should be the single line variety and should use // followed by a single space.

Comments should always either be placed above or to the left of the code that it is referencing and should never come below the code.

While there are no minimum comment requirements and certainly some very small routines need no commenting at all, it's hoped that most routines will have comments reflecting the developers intent and approach. (i.e. how you're thinking about things). You shouldn't need to comment "what" code is doing.
<br>**`Do`**
```
// iterate through the grid and save the x,z position of the keys
for(int z = 0; z < m_height; z++) { // rows then cols
	for(int x = 0; x < m_width; x++) {
 		if(m_grid[x][z] == "*") {
			m_keyPosition.push(new point(x,z));
        }
    }
}
```
<br>**`Do NOT`**
```
//here we are looping through the grid looking for *
for(int z = 0; z < m_height; z++) {
	//outside
	for(int x = 0; x < m_width; x++) {
    	//inside
 		if(m_grid[x][z] == "*") {
			m_keyPosition.push(new point(x,z)); 
            //push the position into the list
        }
    }
}
```
***

## Spacing

Space can improve readability by decreasing code density. Here are some guidelines for the use of the space character within code:

**Use a single space after a comma between function arguments.**
<br>**`Do`**<br>
`SomeFunction(myChar, 0, 1);`

<br>**`Do NOT`**<br>
`SomeFunction(myChar,0,1);`

**There are no spaces between a function name and the opening parenthesis.**
<br>**`Do`**<br>
`SomeFunction();`

<br>**`Do NOT`**<br>
`SomeFunction ();`

**There should be a single space before and after comparison operators.**
<br>**`Do`**<br>
`if(x == y)`

<br>**`Do NOT`**<br>
`if(x==y)`
***

## Naming

ALL variables are to follow the **lowerCamelCase** convention.

ALL classes, structures, enumerators and functions use the **UpperCamelCase** convention (PascalCasing).

Local variables are NOT prefixed. This gives us a good contrast and keeps our code readable .

Module scope variables are to be prefixed with the **m**_ nomenclature. Unity will strip them for you if they are visible in the inspector. (Thanks Unity!)
<br>**`naming conventions`**
```
public class SomeAwesomeClass { // Class name is UpperCamelCase
  	private int m_moduleVariable = 10; // member var prefixed and lowerCamelCase
  
  	private void SomeAwesomeFunction(int localVariable) { // function name UpperCamelCased 
		int newLocalVariable = localVariable + m_moduleVarialbe;  // easy to spot scope 
	}
}
```
### Considerations - Feedback from the developers
 A suggestion to use the alternate **variableName**_ postfix was made, this however was ultimately rejected for several reasons.

    1. Unity will mask out m_ in the inspector and just show the variables name, it won't however mask out varName_.
    2. m_ is a faster way to get to your member variable with intel-sense (typing m_ presents all the member variables).
    3. m_varName is easier to spot in code over varName_.
    4. varName_.someProperty looks disjointed and broken, we want clean and easy to read code. 
***

## Single Responsibility

A given class should be, ideally, responsible for just one task.

The idea behind "Single Responsibility" is that each class does its own little task, and then you can solve larger goals by combining these little tasks together. If this sounds like I’m talking about components or the component model, it’s because the two work together.

Unity is designed around the idea of "separation of functionality" into reusable parts, Single Responsibility is perhaps the most important principle here.



<MORE TO COME>