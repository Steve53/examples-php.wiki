View the [source code](/Steve53/examples-php/blob/master/06-objects/objects.php).

Run at the command line:

    php objects.php

Run under the debugger:

    phpdbg objects.php

Defines class Dog. Defines class Husky, which extends Dog.
Constructs a Dog and a Husky, and prints the values of member variables.

A class can have constants, variables (called properties), and functions (called methods).
A variable contains an object reference, rather than a copy of the entire object.
Use -> to refer to properties and methods. The pseudo varaiable $this is available when a
method is called from within an object context.

A constructor is named construct preceded by two underscores:

    __construct

If a child class defines a constructor, the parent
constructor is not called automatically. Use parent:__construct to call the
parent constructor.

[Classes and Objects](http://php.net/language.oop5)

[Constructors and Destructors](http://php.net/manual/en/language.oop5.decon.php)

[Static Keyword](http://php.net/manual/en/language.oop5.static.php)

[Object Cloning](http://php.net/manual/en/language.oop5.cloning.php)

[Object Serialization](http://php.net/manual/en/language.oop5.serialization.php)

