View the [source code](/Steve53/examples-php/blob/master/04-iteration/iteration.php).

Run at the command line:

    php iteration.php

Run under the debugger:

    phpdbg iteration.php

Demonstrates for, foreach, and while.

    ...
    $prices = array(5, 6, 3, 20, 18, 150);
    foreach($prices as $p) {
      print $p . "\n";
    }
    ...

To modify array elements in a loop, precede the variable name with &.

    foreach($prices as &$p) {
      $p*= 1.2;
    }

To print the value of an array, use
[print_r](http://php.net/manual/en/function.print-r.php).

    foreach($prices as &$p) {
      $p*= 1.2;
    }
    print_r($prices);

[Control Structures](http://php.net/manual/en/language.control-structures.php)

[for](http://php.net/manual/en/control-structures.for.php)

[foreach](http://php.net/manual/en/control-structures.foreach.php)

[while](http://php.net/manual/en/control-structures.while.php)






