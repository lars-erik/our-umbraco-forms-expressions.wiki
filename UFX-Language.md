The UFX language has a basic expression syntax:

    <program>           ::= <statement> | <statement> <program>

    <statement>         ::= <assignment> | <expression> | <ifBlock> | <empty>

    <ifBlock>           ::= "if" <expression> <program> "end" | "if" <expression> <program> "else" <program> "end"

    <assignment>        ::= <assignable> <equals> <expression>
    <expression>        ::= <term> | <unary expression> | <binary expression>
    <group expression>  ::= "(" <expression> ")"

    <assignable>        ::= <identifier> | <field value>
    <term>              ::= <number> | <group expression> | <assignable> | <boolean>
    <unary expression>  ::= <unary operator> <term>
    <binary expression> ::= <expression> <binary operator> <expression>

    <function call>     ::= <function name> "(" <argument list> ")"
    <argument list>     ::= <expression> | <expression> "," <argument list>
    <function name>     ::= "power" | "round" |
                            "ceiling" | "floor" |
                            "ifblank"

    <assign>            ::= "="
    <unary operator>    ::= "+" | "-"
    <binary operator>   ::= "+" | "-" | "*" | "/" | <equality>
    <equality>          ::= "equals" | "=="

    <field value>       ::= "[" <field name> "]"
    <field name>        ::= # name of field, incl. spaces
    <identifier>        ::= # one word identifier, variable
    <string>            ::= '"' {text} '"' | "'" {text} "'"
    <number>            ::= 0-9*
    <boolean>           ::= true | false

## Details

### Program

    <program>           ::= <statement> | <statement> <program>

A program is built up of statements separated by line feeds.

**Example**

    x = 5
    [field] = x * 2

### Statement

    <statement>         ::= <assignment> | <expression> | <empty>

A statement is either an assignment or an expression. Expressions on their own are useless in the current implementation.

**Example**

    x = 5

### If block

    <ifBlock>           ::= "if" <expression> <program> "end" | "if" <expression> <program> "else" <program> "end"

Allows for conditional execution of statements.

**Example**

    if x == 5
       y = 2
    else
       y = 3
    end

### Assignment

    <assignment>        ::= <assignable> <equals> <expression>

An assignment can be done to a variable or a form record field.  

**Example**

    x = [field value]
    [another field value] = x / 2

### Expressions

    <expression>        ::= <term> | <unary expression> | <binary expression>

An expression is a value or a calculation of two values.

**Example**

    5 + 2
    
### Group expression
    
    <group expression>  ::= "(" <expression> ")"

A group expression is an expression that is evaluated before used in other expressions.

**Example**

    5 * (5 + 1)
    
### Assignable

    <assignable>        ::= <identifier> | <field value>

An assignable is either a variable or a field value.

**Example**

    x = 5
    [field a] = x + 1
    
### Term

    <term>              ::= <number> | <group expression> | <assignable> | <boolean>

A term is either a number, a group expression or an assignable.

**Example**

    5
    
### Unary expression

    <unary expression>  ::= <unary operator> <term>                                # not done yet

An unary expression is a signed term

**Example**

    x = 5
    y = -x
    
### Binary expression

    <binary expression> ::= <expression> <binary operator> <expression>

A binary expression is an operation on two terms.

**Example**

    x + 5
    
### Function call

    <function call>     ::= <function name> "(" <argument list> ")"
    <argument list>     ::= <expression> | <expression> "," <argument list>
    <function name>     ::= "power" | "round"

A function call is a call to any of the built-in functions. Functions will be added over time when needed.

**Example**

    kb = power(2, 10)
    
### Operators

    <unary operator>    ::= "+" | "-"
    <binary operator>   ::= "+" | "-" | "*" | "/"
    <equals>            ::= "="

Basic arithmetic operators are included. Assignment is done using `=`

**Example**

  x = -2 * [some field]

### Assignables

    <field value>       ::= "[" <field name> "]"
    <field name>        ::= # name of field, incl. spaces
    <identifier>        ::= # alpha numeric identifier, variable
    
Variables are non-keyword alphanumeric identifiers like `x`. Fields are referenced using square brackets like `a question in the form?`.

**Example**

    x
    [a field]