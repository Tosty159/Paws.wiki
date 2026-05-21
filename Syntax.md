# Lexicon
The Paws' lexicon is made up of four main categories:
## Data types
Data types are identifying labels that indicate the kind of value the program is interacting with. In Paws, they are as follows:
* `int`: The int data type represents an integer in mathematics. It is 4 bytes in memory.
* `float`: The float data type represents a real number, up to a certain amount of accuracy, in mathematics. It is 4 bytes in memory.
* `char`: The char data type stores an ASCII character represented as an integer. It is a single byte in memory.
* `bool`: The bool data type, also known as boolean, represents the values of True and False. It is a single byte in memory.

### Data sub-types
Every data type can also be further divided into sub-types; `signed` and `unsigned`. An `unsigned int` is a strictly positive integer, while a `signed int` is an integer that can be either positive or negative.

## Identifiers
An identifiers is an alphanumeric word whose main function is to be a name or an indicator to another component of the program. An identifier must conform to the regex `[_A-Za-z][_A-Za-z0-9]*`.

## Symbols
A symbol is a component in the program with a given identifier. They are defined by an address and a data type. There are three main types of symbols:
* **Variables**: Components to store values indicated by the data type. A variable is *mutable*, in the sense that its value *can* be manipulated by the program.
* **Constants**: Components to store values indicated by the data type. A constant is *immutable*, in the sense that its value *cannot* be manipulated by the program.
* **Functions**: Components that represent *sub-programs* and *routines* whose data type indicates the resulting value. They have arguments, which are variables that they manipulate. Functions can also be *overwritten*, which changes the routine they represent.

## Pointers
A pointer is a variable, or a constant, that stores the address of another variable as an `int`; however, it does not have the `int` data type. And instead, the data type of a pointer is reflexive of the data type of the variable whose address it stores using the pointer operator `@`.

## Operators
Operators are instructions for the program to manipulate any component of the Paws language Lexicon. They are identified by their arity, and their affix notation. **This should be its own wiki page, and the table is incomplete.**

|           |   Unary    | Binary | Ternary | Quaternary | Unspecified |
|           |------------|--------|---------|------------|-------------|
| Prefix    | `-`, `+`   |        |         |            |             |
| Infix     |            | `+`, `-`, `*`, `/`, `=`, `+=`, `-=`, `*=`, `/=`, `==`, `<`, `<=`, `>`, `>=`, `&`, `\|`, `^`, `.`, `..` ||||
| Suffix    | `++`, `--` |        |         |            |             |
| Circumfix |            |        |         |            | `()`, `[]`, `{}` |
| Transfix  |            |        | `?:`    |            |             |

# Statements
The Paws' syntax is built around one fundamental building block, **statements**. Every line in a Paws program must be a statement, which follows the regex
```Paws
KEYWORD? IDENTIFIER .* ;
```

## Keywords
A keyword is an alphanumeric word essential for a statement to indicate to the program which kind of statement it is. The keywords and their functions are as follows:
* `let`: Declaration. Example: `let x;`
* `return`: Return statement. Example: `return 7;`
Return statements are special because they must be inside a function.
* `fun`: Function declaration. Example: `fun add(a, b) = { return a + b; };`

## Statements without keywords
There are some statements that come without a keyword, and they are:
* **Declaration**: These statements assign a value to a variable already declared, for example `x = 7;` after the statement `let x;`.
Moreover, an assignment statement can take place on the same like as a declaration statement, like the example `let x = 7;`.