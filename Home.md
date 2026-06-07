Welcome to the Paws wiki!

Paws is an indie programming language made by yours truly as a side project. I aim to make this language as intuitive as Python, as low level as C, and as safe as Rust.

# Intuition
The path I took with intuition does not rely on familiarizing programmers from other languages with Paws' syntax, but instead I though to make the syntax revolve around as little concepts as possible and having as little variations as I could, to make learning the syntax easier for experienced and beginner programmers.

The syntax revolves entirely around its fundamental building block:
## Statements
Statements must always satisfy the regex:
```Paws
KEYWORD? IDENTIFIER .* (= .*)?;
```

A statement's main job is to define a symbol. Check out: [Syntax](https://github.com/Tosty159/Paws/wiki/Syntax).

Tho I said there need to be minimal variations, there are still conditional elements in the regex, but those exceptions are only two kinds of statements:
1. **Variable/constant assignment** and **declaration**:
* These two statements can be a hybrid and merged into one, but separating them was decided to make Paws more flexible. But with this, a variable/constant assignment must always occur after the declaration of that symbol.
* `let x;` is a variable declaration and `const y: int;` is a constant declaration.
* `x = 7;` is variable/constant assignment.

2. **Return statement**:
* This particular statement is the terrible outlier, because its syntax completely violates the regex because it doesn't have the heart of the statement; the identifier. But I am working on a way to change this.
* `return a - 1;` is a return statement.

## Scopes
On top of the statement, Paws has scopes that are defined using the `{}` [operator](https://github.com/Tosty159/Paws/wiki/Operators). Scopes deserve their own page, which is a WIP. The program initially exists in what's called the **global scope** or the **-1 scope** that is defined without the braces.

Each scope has its own collection of local symbols that it may manipulate, but after the scope is over, the compiler frees all of the local symbols. Scopes are able to go inside other scopes(just how defining scopes puts them inside the global scope), and this gives the *child scope* access to its *parent scope*'s local symbols and the ability to mutate them(if they aren't constant), but this relationship doesn't work the other way around.

### Control flow
Many programming languages treat control flows as statements, such as using `if`, `else`, `while`, `for`, and maybe even `elif`. But Paws does not treat them as statements because they do not contain the identifier, and instead they are [operators](https://github.com/Tosty159/Paws/wiki/Operators) and got a few upgrades. The job of control flows is to summon a sub-routing conditionally and possibly returning a value, so this is the core of all control flows in Paws.

The **if-elif-else** has been reduced to one ternary+ plus operator called the conditional, which can be used like this(this is temporary syntax and WILL be changed in the future):
```Paws
if CONDITION = IF_TRUE : IF_FALSE;
if CONDITION = IF_TRUE : ELIF_CONDITION = ELIF_TRUE : ELIF_FALSE;
```

The **while loop** has been reduced to:
```Paws
while CONDITION = DO (: RETURN)?;
```
The return section is an optional addition to avoid manipulating an externally-defined variable to get a value out of the while loop.

The **for loop** has similar syntax to the while:
```Paws
for (VARIABLE, CONDITION, STEP) = DO (: RETURN)?;
```


# The InterPiler
Another big feature of it, and I'd say the main characteristic, is its **InterPiler**. It is a combination of Interpreter and Compiler, and as the name reflects, it interprets and compiles. The interpretation goes through a lazy interpreter that loves to avoid unnecessary computation and adores pre-evaluation. So, it would rather not make a function call and store it in a variable if you never use that variable "meaningfully", and any computation that is constant, i.e. doesn't depend on user input or an outside variable, is always reduced as far as possible; A statement like `let x = 2 + 5;` is instead processed as `let x = 7;`. Moreover, the compiler part of it is a translator directly from the instructions given by the interpreter to the IR.

# The IR
The Paws programming language has an IR—intermediate representation—because in its goals to be as simple and safe, it needs to be high level, and the IR is the perfect bridge to make machine code and assembly generation easier.

Check out the following pages:
* [Syntax](https://github.com/Tosty159/Paws/wiki/Syntax)
* [Versions](https://github.com/Tosty159/Paws/wiki/Versions)