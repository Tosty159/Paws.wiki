Welcome to the Paws wiki!
**This page is not well-formed, nor is it final. So, take this with a grain of salt.**

# Syntax
## Operators
The following are the only operators that can be used in this version(ordered based on precedence):
* `*`: Multiplication.
* `/`: Division.
*  `+`: Addition.
* `-`: Subtraction.
* `=`: Assignment.
**NOTE:** The assignment operator is considered to be of precedence -1 because it has a meta-role of affecting code components instead of manipulating values.

## Parentheses in arithmetic
Arithmetical expressions can be grouped using parentheses `()` to influence precedence. Any sub-expression wrapped in parentheses have the highest precedence in the whole expression.
```Paws
1 * (2 + 3) - 1
    ^^^^^^^
    Calculated first
```

## Comments
Comments are sections of code that are ignored by the compiler, they are defined using `//` and can be anywhere in a line.
**NOTE**: Everything after `//` in a line is a part of the comment, and any code written after it(in the same line) is not going to be executed by the compiler.
```Paws
// This is a comment
```

### Statement
Every line of code is a statement, which must have the form:
```Paws
KEYWORD? IDENTIFIER .* ;
```
**NOTE:** The compiler does accept any syntax between the identifier and the semicolon, but this does not mean the code would compile unless it adheres to the syntax of other elements(variables, functions, ..., etc).
### Variables
Variables are declared using the `let` keyword, and assigned a value using the `=` assignment operator.
```Paws
let x;
x = 7;
let y = x - 2;
```

In this code snippet, the variable `x` is declared and assigned the value `7` on the second line. Then the variable `y` is declared and assigned the value `x-2` on the same line.

## Block
A block of code is a collection of statements wrapped in `{}`.
```Paws
{
	statement1
	statement2
}
```
Indentation is not necessary to create a block. So the block presented in the last snippet of code is equivalent to the following block:
```Paws
{
statement1
statement2
}
```

## Functions
Functions are declared using the keyword `fun`, its inputs are wrapped in `()` right after the identifier, and it is assigned a block of code using the `=` assignment operator.
The code block assigned to a function **must** contain a return statement, which is defined using the `return` keyword.
```Paws
fun add(a, b) = {
	return a + b;
};
```

A function can also be called using its identifier followed by parameters enclosed by `()`. When a function is called, it is replaced with the value in its return statement.
```Paws
let sum = add(2, 3);
```
The variable `sum` will get the value `5` because the function call would return `2 + 3` as per the return statement of the function `add`.
**NOTE:** Function calls are not standalone, and must always be values of a variables.

# Scope
**The code snippets in this section are not written using correct syntax, and should be treated as pseudo-code unless explicitly stated otherwise.**

Every variable defined exists inside a scope, that is a region of code where it can be accessed. The primary scope is the *global scope*, and every block of code has its own scope.
```Paws
let x = 7; // <- Exists in the global scope

{
	let y = 2; // <- Exists in the block's local scope
}

let z = x + y; // <- Fails because y is in the block's local scope while z is in the global scope
```

Since functions are defined using blocks, they also have scopes of their own. A function's arguments also belong to the function's local scope and not to the global scope.
```Paws
fun foo(x) {
	let y = x * x;
	return y;
};
```
**NOTE:** Even tho the function returns `y` does not mean the variable is accessible outside of its scope, and only its value is returned.

## Sub-scopes
A scope defined inside another scope is called a *sub-scope*.
```Paws
{
	// Scope
	let x = 7;
	{
		// Sub-scope
		// This scope can access the variable x
		let y = x * x;
	}
	// This scope cannot access the variable y
}
```

The idea of sub-scopes extends to functions, and the syntax
```Paws
fun one_plus_square(x) {
	fun square(x) = {
		return x * x;
	}
	return square(x) + 1;
}
```
**NOTE:** Even tho the arguments of the functions `one_plus_square` and `square` are both called `x`, they are different from each other. For the sake of explanation, call the scope of `one_plus_square` scope 1 and the scope of `square` scope 2. The function `square` uses the variable `x` defined in scope 2 and not the one defined in scope 1, effectively overwriting it *only* in scope 2. This *does* mean that the variable `x` from scope 1 is inaccessible in scope 2, which is why it is advised to use different argument names for sub-scopes.