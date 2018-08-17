# Arithmetic

Like all LISPs, BuBBLE still has parens, and all functions come at the beginning (prefix notation). Here's some examples for simple arithmetic:

## Addition: 
    $ (+ 1 3) => 4

## Subtraction:
    $ (- 4 2) => 2 

## Multiplication: 
    $ (* 3 3) => 9 

## Division: 
    $ (/ 6 2) => 3

## Modulus: 
It matters that the bigger number comes first, or else it will just return the first number.

    $ (mod 7 5) => 2 

## Remainder: 
It works like modulus.

    $ (rem 7 5) => 2

## Quotient: 
If you put the smaller number first, it will always return 0. It finds the closest number that multiplies to the biggest number. 

    $ (quot 16 3) => 5

5 * 3 = 15, and 16 is the next closest number.

## Eqv, Equal and Not=
So there is Eqv and Equal to test for more restrictive (eqv) comparison, and more loose (equal) comparison. not= is generic, and can be used for everything.
 
    $ (equal '(1) 1) => true
    $ (eqv '(1) 1) => false
    $ (eqv '1 1) => true 

    $ (not= 2 4) => true

# Comparison 

## Less Than / Equal to
    $ (lt 4 5) => true
    $ (lt 5 4) => false

    $ (lte 6 6) => true
    $ (lte 4 6) => true

## Greater Than / Equal to
    $ (gt 10 5) => true
    $ (gt 5 10) => false

    $ (gte 10 10) => true
    $ (gte 5 10) => true

# Bitwise Operators

## And
Takes 2 arguments that both args have to evaluate (or be) a boolean and be true

    $ (and (eq 1 1) (equal '1 1)) => true

## Or 
Takes 2 arguments that both args has to evaluate (or be) a boolean and 1 of them has to be true

    $ (or (lt 5 4) (gt 10 6)) => true

## Not 
Takes an (boolean) argument and returns the opposite of the argument

    $ (not true) => false
    $ (not (eq 2 1)) => true





