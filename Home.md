Welcome to the Paws wiki!

Paws is an indie programming language made by yours truly as a side project. I aim to make this language as intuitive as Python, as low level as C, and as safe as Rust.

# Intuition
To make the language intuitive, I did not lean to making it resemble any existing syntax. But instead, I aimed for a program where, almost, everything the programmer writes has a simple predictable pattern.

A program's job is to define, manipulate, and use **symbols** to compute a final value. A symbol is data container which encompasses programming concepts such as variables, constants, functions, closures, structs, enums, classes, etc.

A Paws' program is composed of statements, whose purpose is to define a symbol, manipulate, or use it.
## Statements
The golden rule of statements is that they, almost always, follow the regex:
```Paws
identifier: type = expression;
```

The three components of the statement declare all the information necessary for the symbol. The identifier is its name that can be use to refer to it, the type declares the kind of data it stores, and the expression is the data it stores.

Read more: [Syntax](https://github.com/Tosty159/Paws/wiki/Syntax)

# The InterPiler
Another big feature of it, and I'd say the main characteristic, is its **InterPiler**. It is a combination of Interpreter and Compiler, and as the name reflects, it interprets and compiles. The interpretation goes through a lazy interpreter that loves to avoid unnecessary computation and adores pre-evaluation. So, it would rather not make a function call and store it in a variable if you never use that variable "meaningfully", and any computation that is constant, i.e. doesn't depend on user input or an outside variable, is always reduced as far as possible; A statement like `let x = 2 + 5;` is instead processed as `let x = 7;`. Moreover, the compiler part of it is a translator directly from the instructions given by the interpreter to the IR.

# The IR
The Paws programming language has an IR, intermediate representation, to serve as a bridge between the language and machine code when translating from Paws to whichever assembly the device uses.

Check out the following pages:
* [Syntax](https://github.com/Tosty159/Paws/wiki/Syntax)
* [Versions](https://github.com/Tosty159/Paws/wiki/Versions)