# Defining Variables

## def
Variables are declared by using the function `def`, has an unquoted name and a certain value attached to it. In addition, variables can be set to every type and list possible, even functions if you needed too. Like other LISPs, variables are immutable, so once a variable is defined, it cannot be changed unless you define it again or use `set!`: more on that later. 

ex:

    (def x 1) => 1 
    x => 1
    (+ x 1) => 2
    x => 1

    (def y (if (eq 0 0) #t #f)) => true
    y => true

## set! 
Like Clojure's `swap!` (but with atoms) or Scheme's `set!`, you can *permanently* change a variable instead of redefining it.

ex: 

    (def x 1) => 1
    x => 1 
    (set! x 2) => 2 
    x => 2 
    (set! x (+ x 3)) => 5 
    x => 5
    