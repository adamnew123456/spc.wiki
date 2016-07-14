This proposal is intended as a way to flesh out the alternatives to *Require Namespaces* which are more in line with other languages. It has not yet been fully fleshed out.

# File Namespaces

Each file must contain a namespace declaration of the form `(namespace IDENTIFIER)`, which is used as the context for defining the values in the rest of the file.

Namespaces are used by explicitly prefixing all names with the namespace from which they come. No form of aliasing or shortening is made by this proposal.

For example:

    ; a.lisp
    (namespace a)
    (require "b.lisp")
    (declare (main (function byte)))

    (define main ()
     (declare)
     (return (b:some-func)))
 
    ; b.lisp
    (namespace b)
    (declare (some-func (function byte)))
    (export 'some-func)

    (define some-func () ...)