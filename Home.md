Welcome to the Paws wiki!

Paws is an indie programming language made by yours truly as a side project. I aim to make this language as intuitive as Python, as low level as C, and as safe as Rust.

Another big feature of it, and I'd say the main characteristic, is its **InterPiler**. It is a combination of Interpreter and Compiler, and as the name reflects, it interprets and compiles. The interpretation goes through a lazy interpreter that loves to avoid unnecessary computation and adores pre-evaluation. So, it would rather not make a function call and store it in a variable if you never use that variable "meaningfully", and any computation that is constant, i.e. doesn't depend on user input or an outside variable, is always reduced as far as possible; A statement like `let x = 2 + 5;` is instead processed as `let x = 7;`. Moreover, the compiler part of it is a translator directly from the instructions given by the interpreter to the IR.

The Paws programming language has an IR—intermediate representation—because in its goals to be as simple and safe, it needs to be high level, and the IR is the perfect bridge to make machine code and assembly generation easier.

Check out the following pages:
* [Syntax](https://github.com/Tosty159/Paws/wiki/Syntax)
* [Versions](https://github.com/Tosty159/Paws/wiki/Versions)