# File Input
Inputting to a file is easy - it doesn't matter what extension the file is, but in this Wiki, I'll be using .txt files

## Writing 
So, to write to a file, you first have to set up a port (think of boats), where the file can be edited (like a boat coming to the port) and then you `closeoutput` (like a boat leaving the port with new contents). To write contents, you use `write`. For loading a file, you can copy the whole file path, or if it's in the BuBBLE/src directory (this github repo), you don't have to use the whole file path.

Example for writing a file: 

    (def a-port (openoutput "somefile.txt")) => <port>

    (write "something" a-port) => true

If you try to do use any other File IO functions before closing the port, the REPL will close because the file is busy
 
    (close w)

Now if you view the file, "something" was written to it. Yay!

## Reading
Like writing to a file, reading a file goes through the same process of defining a port, doing whatever you need to do, then closing the port. 

ex:

    (def another-port (openinput "somefile.txt") => <port>
    (read another-port) => "something"
    (closeinput another-port) => true

## readcontents/readall
Instead of doing all the opening ports, reading the file, etc, etc... you can just use `readcontents` with a file. `readall` is the same thing, but returns a list with the contents as a string

ex: 

    (readcontents "somefile.txt") => "something"
    (readall "somefile.txt") => ("something")

# REPL IO

## Write
You can use write without a port, which writes a line including a newline, but returns "true" every. single. time. 
  
    (write "hi") => hi
                    true

## Print
Write, but with the coolness of not returning `true` after everything! Yay! (It doesn't return a newline... yet)

    (print "hi") => hi

## Read
Reading without a port makes it take an input, then returns the input. You can do a lot with this, trust me.

    (read) -- the input is "hi" -- => hi
    (def example (read)) -- the input is '(1 2 3) -- => '(1 2 3)
    (list? example) => true