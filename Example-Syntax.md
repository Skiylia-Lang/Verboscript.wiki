The following page lists example syntax, as well as a link to each issue that tracks the changes:

# Data Types

## Numbers

Issue on this topic can be found [here](../issues/8)

numbers can be represented by their symbols, or their literal spelling:

`6`, `six`, `7.9`, `seven point nine`

Do we allow mixing of symbol and literal?

`13 point 9`

Does this language utilise fractional parts?

ie: can `8.12` be represented as `eight and twelve hundreths`, or only `8 point one two`?

(Standard english disregards `eight point twelve` as bad form`)

What about raw fractions?

`seven halves`, `9 over 6`, `eight on thirteen`

Do we have native support for binary and other base systems?

ie: `six in binary` (0b110)

`The hexidecimal A6E2` (42542)

## Strings

Issue on this topic can be found [here](../issues/9)

How do we represent strings?

Do we use quotation marks:

`"Hello there"`

or do we allow anything to be a string with no marking

ie: `Hello there`

How do strings and numbers interact?

is `"six"` a string, or a number, or both?

what about `"6"`?

# Operations

Issue on this topic can be found [here](../issues/10)

The Language should probably allow both symbol and literals, so that statements can be written either in english or maths

following above, this should definitely allow:

#### Addition

`5 + 6`, and `5 plus 6`, and `5 add 6`

What about slightly more verbose?

`the addition of 5 with 6`, or `the sum of 5, 6, and 8`

#### Subtraction

`5 - 6`, `5 minus 6`

#### Multiplication

`5 * 6`, `five times six`

What about `five multiplied by six`?

#### Division

`5 / 6`, `5 divided by six`

If we natively allow fractions in numbers, is `six over five` identical to declaring `1.2`?

# Variables

Issue on this topic can be found [here](../issues/4)

Languages without the ability to manipulate variables would be a touch lacking, so this is definitely a needed feature:

## Declaration

Python example:

```python
x = 5
```

C example:
```c
int x; x=5;
```

Verboscript idea:
```
store 5 in the variable called x

make x have a value of 5
```

## Assignment

Aditionally, languages support reassigning variables:

python:

```python
x = "hello there"
```

example idea in verboscript:

```
set x to hello there
```

## Augmented assignment:

Some languages also support assignment and modifying in place:

python example:

```python
x = x + 5
x = 6 * x

#can be written as 

x += 5
x *= 6
```

which in verboscript could be:

```
add five to x
multiply x by six
```

# Comments

Issue on this topic can be found [here](../issues/7)

single line comments:

C:

```c
// this is a comment
```

Python:
```python
# this is a comment
```

Block (multi line) comments

C:
```c
/* this entire thing is a comment
Every single line, in fact */
```
Python:
```python
‘’’ this entire thing is a comment
Every single line in fact ‘’’
```

Verboscript:

Line comment `Comment: this line is a comment`

Block Comment: TBD