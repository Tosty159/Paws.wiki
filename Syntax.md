# Introduction
A Paws' program is composed of statements and comments. Comments are regions of the program that the compiler ignores entirely. They represent information that the programmer is trying to give to the person reading the code, which could be themself.
## Comments
A comment must always begin with `//` and ends at the nearest new line or end of file.
```Paws
// This is a comment
```

# Statements
Statements have a singular purpose of introducing, manipulating, or utilizing a symbol. A symbol is a region in memory that stores data, examples of it are a variable, constant, function, struct, enum, etc. To define a symbol, a statement only requires three parts. First is the identifier, a word that follows the regex `^[a-zAZ_][a-zA-Z0-9_]*$`. This represents the symbol's name which can be used to refer to it from other regions of the program. Second is the data type, which represents the *kind* of data it stores within it. And finally is the expression, the actual data the symbol refers to.

To stay true to the [intuition](https://github.com/Tosty159/Paws/wiki#intuition) that Paws' offers, there is a simple pattern for all statements broken very rarely:
```Paws
identifier: type = expression;
```

## Data Types
The data type is a word that indicates the kind of data a symbol stores, and therefore it determines its size within memory. A full list of data types is not ready, and I might consider creating a whole wiki page for data types alone because they are that interesting and unique.

## Expressions
An expression is a component of the program that represents a value. It may be the literal value such as `0`, or an operation that results in the desired value like `1 + 1`.

The following headers are placeholders, I'll fill them up when I have the energy.
### Literals

### Scopes

### Operations

# Exceptions to the Golden Rule of statements