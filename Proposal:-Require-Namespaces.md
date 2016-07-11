# Require Namespace

To avoid namespace collisions, and increase each module's control over its namespace, each require statement will be required to be of the form `(require IDENTIFIER STRING)`. The identifier in this statement is the *require namespace*, and it must be unique in each file.

# Namespace Access

Accessing any identifier in the required module will require prefixing the identifier with a *namespace prefix*, which is denoted as `IDENTIFIER:`, where the identifier is the same as the identifier from the require statement. 

For example, this would require the following code:

    (require "lib/io.lisp")
    (declare (hello-world (ascii "Hello, World!\n"))
             (main (function byte)))
    
    (define main ()
     (declare)
     (println hello-world))

To be modified into code that looks like this:

    (require io "lib/io.lisp")
    (declare (hello-world (ascii "Hello, World!\n"))
             (main (function byte)))
    
    (define main ()
     (declare)
     (io:println hello-world))

# Recursive Namespaces

Recursive namespaces, which are instances where a module exports a namespace that it has imported, are allowed. Doing this requires the implementation of another proposal, **Revamped Exports**.

# The Empty Namespace

The *empty namespace* is the require namespace which points at the currently compiled module, and is denoted by the single colon `:`. It is added to add regularity, and avoid corner cases when walking recursive namespaces.

This means that the above program is equivalent to the one below:

    (require io "lib/io.lisp")
    (declare (hello-world (ascii "Hello, World!\n"))
             (main (function byte)))
    
    (define main ()
     (declare)
     (io:println :hello-world))