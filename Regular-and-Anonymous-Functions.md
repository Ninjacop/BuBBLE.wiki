# Regular Functions 
Functions! Now we're talking! Regular functions are like Clojure, but a little different. You declare it with `defn`, add a name, add some parameters, then the body of the function. Seems simple right? Don't worry, it is. 

Arguments go like this: 

    (defn name ( parameters )
          ( body of the function ))

ex: 

    (defn exponent (x)
        (if (eq x 1)
            1
            (* x x))) => (use (x) ...)

when defining a function, it will always return `(use (x) ...)` because it's the REPL just saying that "hey, your function works!"

    (exponent 2) => 4

## Anonymous/Lambda Function
*literally* every functional programming language has some type of `lambda` or `fn`, but this type of lambda function is a little bit different: its uses `use`

Arguments go like this:

    ((use ( this/these parameter/s ) ( in this expression )) which the parameter/s has/have this/these values)

ex: 

    ((use (x) (+ x 5)) 3) => 8

    