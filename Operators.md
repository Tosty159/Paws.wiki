An operator is a part of the Paws Language lexicon and is responsible for instructing the program on how to manipulate other components of the program.

**NOTE**: Logical and bitwise operators are unified in Paws unlike other programming languages. So, the NOT, AND, OR, and XOR operators work on all types.

# Arity and affix notation table
They can be divided based on their arity and affix notation:
|           |   Unary    | Binary | Ternary | Quaternary | Arbitrary |
|-----------|------------|--------|---------|------------|-------------|
| Prefix    | `-`, `!`   |        |         |            |             |
| Infix     |            | `+`, `-`, `*`, `/`, `%`, `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `&`, `\|`, `^`, `:` ||||
| Suffix    | `++`, `--` |        |         |            |             |
| Circumfix |            |        |         |            | `()`, `[]`, `{}` |
| Transfix  |            |        | `?:`    |            |             |

**The table is incomplete and can be changed in the future.**

# Functionality
This section will be sub-divided based on the entries of the table in the previous section.

## Unary prefix
* The negation operator `-` flips the most significant bit. On a signed type, it has the effect of multiplying by negative one.
* The NOT operator `!` flips every bit(regardless of data type). Not recommended for usage on a `char` type.

## Unary suffix
* The increment operator `++` adds one.
* The decrement operator `--` subtracts one.

## Binary infix
* The addition operator `+` performs addition on its two operands.
* The subtraction operator `-` performs subtraction on its two operands.
* The multiplication operator `*` performs multiplication on its two operands.
* The division operator `/` performs division on its two operands.
* The modulo operator `%` returns the remainder of the division of left operand by the right operand.
* The assignment operator `=` assigns a value to a symbol.
* The add-assignment operator `+=` assigns to the left operand the value returned by adding the left and right operands.
* The sub-assignment operator `-=` assigns to the left operand the value returned by subtracting the right operand from the left operand.
* The mul-assignment operator `*=` assigns to the left operand the value returned by multiplying the left and right operands.
* The div-assignment operator `/=` assigns to the left operand the value returned by dividing the left operand by the right operand.
* The mod-assignment operator `%=` assigns to the left operand the value returned by performing the left operand modulo the right operand.
* The equality operator `==` checks if the two operands are equal, returning a boolean.
* The inequality operator `!=` checks if the operands are different, returning a boolean.
* The less than operator `<` checks if its left operand is less than its right operand, returning a boolean.
* The less than or equals operator `<=` is a combination of the equals and the less than operator.
* The greater than operator `>` checks if the left operand is greater than the right operand, returning a boolean.
* The greater than or equals operator `>=` is a combination of the equals and the greater than operator.
* The AND operator `&` performs logical AND on every bit of the left operand with the bit of the right operand found at the same position.
* The OR operator `|` performs logical OR on every bit of the left operand with the bit of the right operand found at the same position.
* The XOR operator `^` performs logical XOR on every bit of the left operand with the bit of the right operand found at the same position.
* The typing operator `:` assigns a data type (right operand) to a [symbol](https://github.com/Tosty159/Paws/wiki/Syntax#symbols) (left operand).

## Ternary transfix
* The conditional operator `?:` takes a boolean as its first operand and returns its second if the boolean is true, or its third operand if otherwise.

## Arbitrary circumfix
The arbitrary circumfix operators are also called **grouping operators**.
* The tuple operator `()` groups a collection of code components into a tuple, using the punctuation `,` to separate each two.
* The list operator `[]` groups a collection of code components into a list, using the punctuation `,` to separate each two.
* The block operator `{}` groups a collection of statements into a block.

# Precedence
Precedence is a numerical value assigned to every operator to determine which operation get performed first. If an operator has a higher precedence, this means it will be evaluated before other operators with less precedence. And if two operators both have the same precedence, **associativity** determines the evaluation order.
* *Right-associative* operators of the same precedence are evaluated right-to-left.
* *Left-associative* operators of the same precedence are evaluated left-to-right.

The full precedence table of the operators in Paws is as follows:
| Precedence | Operator(s)      | Associativity |
|:----------:|:-----------------|:--------------|
| 100        | `()`, `[]`, `{}` | N/A           |
| 99         | `:`              | right         |
| 50         | `++`, `--`       | left          |
| 40         | `-`(unary), `!`  | right         |
| 20         | `*`, `/`         | left          |
| 15         | `%`              | left          | 
| 10         | `+`, `-`(binary) | left          |
| 7          | `==`, `<`, `<=`, `>`, `>=`| left |
| 6          | `&`              | left          |
| 5          | `^`              | left          |
| 4          | `\|`             | left          |
| 0          | `=`, `+=`, `-=`, `*=`, `/=`, `%=`| right |