# Conditionals 
There's not much here (for now), but feel free to view what is already here

## if 
Ah, the most ubiquitous conditional to rule them all. 

Arguments go like this: 

    (if ( conditional expression )
        ( evaluate when condition is true ) 
        ( evaluate when condition is false ))

ex:
 
    (if (eq 1 4) "this is true" "this is false") => "this is false"

    (if (eq "ham" "ham") 
        (+ 5 7) 
        (+ 2 8)) => 13


## cond
THE BEST FUNCTION IN THE WORLD - it is so great because instead of doing countless `if, then, else if...` statements, it combines this all into one. Shares the syntax with Common Lisp and co.

Arguments go like this:

    (cond 
        (( conditional expression ) ( evaluate when true )) 
        (( do this over and over until you are done )))

ex: 

    (cond 
        ((eq 1 2) (print "hello"))
        ((eq 1 3) (print "there"))
        ((eq 1 4) (print "General"))
        ((eq 1 1) (print "Grievous"))) => "Grievous"

## case 
when you need a more complex `cond`, case is here to help. Syntax is shared with Scheme and similar to Racket.

Arguments go like this:

    (case ( expression that will maybe evaluate to something or just a value ) 
        (( possible true values ) ( return this expression )) 
        (( keep doing this ) ( until you're done )))

ex: 

    (case (concat "do" "g") 
            (("cat" "mouse") (print "Tom and Jerry"))
            (("blue" "dog") (print "Blues Clues"))) => "Blues Clues"