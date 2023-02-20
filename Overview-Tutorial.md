## Before you get started...

If you have never written or read FORTH code before, check out [this great tutorial](https://skilldrick.github.io/easyforth/) by Nick Morgan. It will run you through the basic rules of FORTH and even walk you through writing a small game. This page is not a tutorial for those who are unfamiliar with FORTH, rather it is an overview of the differences between GBForth and most other FORTHs.

## Literals
Most FORTH systems deal almost exclusively with decimal numbers whereas GBForth allows you to use hexadecimal, binary, and even octal numbers as literals.
```forth
100d \ = 100
100h \ = 256
100o \ = 64
100b \ = 4
```

## Constants and variables
Traditionally, you define a constant's value by pushing it onto the stack first. However, word-defining words in GBForth have no access to the data stack at compile-time. This makes the syntax for constants a little funky:
```forth
123 CONSTANT SOME-CONST   \ This is how most FORTHs define constants
CONSTANT: SOME-CONST 123h \ This is how you define constants in GBForth
```

Variables are much closer in similarity to a traditional FORTH system:
```forth
VARIABLE SOME-VAR  \ This is how most FORTHs define variables
VARIABLE: SOME-VAR \ This is how GBForth defines variables
```

## Colon definitions
User-defined words in GBForth behave almost exactly the same as traditional FORTHs. The only difference being that there is no way to define compile-time behavior for a word within the GBForth language. Instead, you must rely on embedding Ruby code to affect code compilation. Check out [this page](../Compile-Time-Semantics) if you want to learn more about how to do that.

## Quotations


## Conditionals


...