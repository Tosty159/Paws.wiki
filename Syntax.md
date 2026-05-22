# Comments
Comments are sections of code that the compiler ignores. They can be defined using `//`, and anything between the two slashes and the next line feed or end of file is ignored completely.
```Paws
// This is a comment
```

# Lexicon
## Data types
Data types are identifying labels that indicate the kind of value the program is interacting with. In Paws, they are as follows:
* `int`: The int data type represents an integer in mathematics. It is 4 bytes in memory.
* `float`: The float data type represents a real number, up to a certain amount of accuracy, in mathematics. It is 4 bytes in memory.
* `char`: The char data type stores an ASCII character represented as an integer. It is a single byte in memory.
* `bool`: The bool data type, also known as boolean, represents the values of True and False. It is a single byte in memory.

### Data sub-types
Data types can be further divided into sub-types. They are mainly `signed` and `unsigned`, but only for `int`, `float`, and `char` data types. To indicate a sub-type, the sub-type is written then the data type itself, so it's `signed int` not `int signed`.

Additionally, by default all the aforementioned types are assumed to be signed.

## Identifiers
An identifiers is an alphanumeric word whose main function is to be a name or an indicator to another component of the program. An identifier must conform to the regex `[_A-Za-z][_A-Za-z0-9]*`.

## Symbols
A symbol is a component in the program with a given identifier. They are defined by an address and a data type. There are three main types of symbols:
* **Variables**: Components to store values indicated by the data type. A variable is *mutable*, in the sense that its value *can* be manipulated by the program.
* **Constants**: Components to store values indicated by the data type. A constant is *immutable*, in the sense that its value *cannot* be manipulated by the program.
* **Functions**: Components that represent *sub-programs* and *routines* whose data type indicates the resulting value. They have arguments, which are variables that they manipulate. Functions can also be *overwritten*, which changes the routine they represent.

## Pointers
A pointer is a variable or a constant that stores the address of a symbol as an `int`; however, it does not have the `int` data type itself. To specify that a variable/constant is a pointer, the pointer operator `@` is used to prefix the data type of the symbol pointed to.
```Paws
let x: int = 7;
let ptr: @int = @x;
```

To *dereference* a pointer, to get the value of the data pointed to, the pointer operator `@` is used here as well. To understand how this operator works, please refer to the [operators'](https://github.com/Tosty159/Paws/wiki/Operators) page of the wiki.

### Arrays and strings
Arrays are continuous sequences in memory of elements that have the same data type. To use an array, all we need is a pointer to the first element and to know the size of each element in bytes, and to access every next element all that needs to be done is to add that size of each element to the pointer.
Strings are a kind of arrays, what makes them special is that their elements have the data type `char`. Therefore, a string is a `char @` pointer and to access every next character we add 1 to it.

## Operators
An [operator](https://github.com/Tosty159/Paws/wiki/Operators) is a part of the Paws Language lexicon and is responsible for instructing the program on how to manipulate other components of the program.

# Statements
The Paws' syntax is built around one fundamental building block, **statements**. Every line in a Paws program must be a statement, which follows the regex
```Paws
KEYWORD? IDENTIFIER .* ;
```

On top of this regex, a statement may be empty which does nothing.

## Keywords
A keyword is an alphanumeric word essential for a statement to indicate to the program which kind of statement it is. The keywords and their functions are as follows:
* `let`: Variable declaration.
* `const`: Constant declaration.
* `fun`: Function declaration.
* `return`: Return statements.

## Types of statements
Statements can be divided into two main kinds, with and without keywords:
### Statements with keywords
This kind of statement is one of three; variable, constant, or function declaration. All three have extremely similar syntax.
```Paws
let x; // Declares the variable x in memory, infers its data type based on context
let y: float; // Declares the variable y as a float in memory
const PI: float;
fun isPositive(a: int): bool;
```

### Statements without keywords
This kind of statement is only declaration, which assigns a value to a declared symbol in memory using the assignment operator `=`.
```Paws
let x: int;
x = 7; // Assignment
```

### Hybrid statements
Hybrid statements are statements that are composed of multiple statements, mainly declaration + assignment.
```Paws
let x: int = 7; // This is the same as let x; x = 7;
```

# Scopes
A scope is a region of code that contains a collection of local symbols. By default, everything belongs to a the global scope unless a new scope using the block operator `{}` is defined.
```Paws
let x = 7; // <- This exists in the global scope
{
	let y = 12; // <- This exists in the local scope of this block
}
```

Once the compiler reaches the end of a scope, any variables and constants defined inside it are freed from memory.

If inside scope1 a scope2 is defined, scope2 is said to be a child scope of scope1 and scope1 a parent scope of scope2. Every variable in a parent scope can be accessed by all its children scopes but not the other way around.
```Paws

{
	const PI = 3.141592; // Constant in the global scope
	{
		// Two variables in the child scope
		let radius = 5;
		let circumference = 2 * PI * radius;
	}
	// The variables radius and circumference have been freed from memory, so the cannot be accessed anymore
}
```

Since functions use blocks to define their bodies, they also have their own scopes which their arguments belong to. And this also means that functions can be defined inside other functions, but the variables inside the child functions cannot be accessed by the parent functions.
```
const PI: float = 3.141592;

fun getCircleArea(radius: float) = {
	fun twoPI() = {
		return 2 * PI;
	};

	return twoPI() * radius;
};
```