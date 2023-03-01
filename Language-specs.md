***
### a preface

This is the language specs for the built in programming language that will be used in Disponens omnia. Disponens omnia is not created as to make code shorter or more efficient; to be fair it is just a wrapper for c++ so that it can interact with my libraries. Disponens omnia is designed to force habits upon the user that make code easy to find, change and most importantly read. There are quite a few syntax specifications that do very little than shine clarity onto a subject so that it can be easily manipulated even by people not as familiar with the syntax of Disponens omnia.

This is very early stages and anything is subject to change.
***
***
### groups
groups are the most important concept in Disponens omnia, as they are used in almost every aspect of it, groups are essentially containers for code to be placed into; whilst nested groups will be aloud only three layers deep will be permitted, I have decided from my experience with folders in unity projects that over organization can be more of a hindrance than an advantage. Groups are defined as so:
```
group <name> {
  <code>
}
```
***
***
### things
things are just an object that can have properties wrappers for parameters such as structs or classes in other programming languages; although things are used much more than raw parameters in Disponens omnia. A thing is defined as so:
```
Thing <relation <path>> <name> (<things>, <parameters>, <functions>) {
  <things>
  <parameters>
  <functions>
}
```
_note: the order of things, parameters, and functions within a thing is arbitrary_

`<relation>` can be one of three states:
```
N/A: no relation has been inputted, create a new thing with name <name>
reference: create a reference to a thing, similar to c++ references
instance: create a thing with the default parameters of <path>
```
paths are written as:
`<path to group>.<name of thing>`
example:
`physics.entities.player`
***
***
### parameters
parameters are like variables in any other typed language. The parameter types are:
```
int: an integer
float: a floating point number
char: a character
string: a series of characters
```
a parameter is defined as:
`<type> <name>(<value>)`
***
***
### functions
functions are just like any other language, they take parameters, execute code and then return a value (unless that function is void). Functions are defined as so:
```
func <type> <name> (<arguments>) {
  <code>
}
```
you cannot define groups inside of functions.
***
***
### boxes
boxes are unique groups that have special properties, boxes can be accessed and defined with:
```
:<BOX NAME>:
  <parameters>
  <things>
  <functions>
;
```
_note: yet again the order of parameters things and functions is arbitrary_

the boxes the user will have access to are as follows:
```
:MAIN: - the entry point of your program, must not be in any group
:STANDARD: - the standard library of Disponens omnia (the standard functions have not yet been decided) you cannot define things into the :STANDARD: box
:CONSTANTS: - this is defined on a per group basis and is where constant parameters (parameters that cannot be changed) are defined
```

***