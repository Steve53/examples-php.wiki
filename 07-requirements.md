View the [source code](/Steve53/examples-php/blob/master/07-requirements/requirements.php).

Install dependencies:

In the directory that contains requirements.php and composer.json:

    composer install

[php.ini issue](http://stackoverflow.com/questions/14437588/having-trouble-installing-composer)

Run at the command line:

    php requirements.php

Run under the debugger:

    phpdbg requirements.php

This example has two files: composer.json and requirements.php.
Composer.jason specifies dependencies. In this case, there is only 
one dependency: nubs/vectorix.

   {
     "require": {"nubs/vectorix": "v1.1.0"}
   }

Before running requirements.php, we run **composer install**. Composer reads
composer.json to see our dependencies, and then looks for packages in
[Packagist](https://packagist.org),
the PHP Package Repository. Composer puts dependencies in the vendor
directory in the root of our example.

The dependencies are a bunch of PHP source files. We need Vector.php, which
defines a namespace and a Vector class:

    <?php
    namespace Nubs\Vectorix;
    use Exception;

    class Vector
    {
      ...

In our code, we require the Vector.php source file, and we
use the Vector class, which is in the Nubs\Vector namespace.

    require "./vendor/nubs/vectorix/src/Vector.php";
    use \Nubs\Vectorix\Vector;

We use **new** to construct a Vector object:

    $v = new Vector([2, 5]);

The
[Vector](https://packagist.org/packages/nubs/vectorix)
class defines a components method that returns an array that
holds the components of the vector.

    $ary= $v->components();
    print $ary[0] . "  " . $ary[1] . "\n";

Here's a method that returns a new Vector:

    $w = $v->multiplyByScalar(3);
    $ary = $w->components();
    print $ary[0] . "  " . $ary[1] . "\n";


[Composer](https://getcomposer.org/)

[GitHub, nubs/vectorix](https://github.com/nubs/vectorix)

[PHP Package Repository, nubs/vectorix](https://packagist.org/packages/nubs/vectorix)


