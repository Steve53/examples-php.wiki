View the [source code](/Steve53/examples-php/blob/master/03-functions/functions.php).

Run at the command line:

    php functions.php

Run under the debugger:

    phpdbg functions.php

Demonstrates defining and calling a function.

    function moviePrice($age) {
      ...

      return $price;
    }

[Functions](http://php.net/manual/en/language.functions.php)


Debugging

    phpdbg functions.php
    ...
    break moviePrice
    run
    ...
    phpdbg> s
    [L4 0x7f8ab7d3e7d0 ZEND_IS_SMALLER_OR_EQUAL $age C0 @0
    /home/steve/examples-php/03-functions/functions.php]
     00003: function moviePrice($age) {
    >00004:   if($age <= 12) {
     00005:     $price = 10;
     00006:   }
    ...
    phpdbg> s
    ...
     00005:     $price = 10;
    >00006:   }
     00007:   else {
     00008:     $price = 15;
    phpdbg> info vars
    [Variables in moviePrice() (2)]
    Address		Refs	Type		Variable
    0x7f8ab7d3ddd0	2	(integer)	$age
    0x7f8ab7d3cb38	1	(integer)	$price

    phpdbg> ev $age $price
    phpdbg> ev $age
    5
    phpdbg> ev $price
    10

In another termimal:

    ps -C phpdbg
    PID TTY          TIME CMD
    13283 pts/1    00:00:00 phpdbg

    gdb -p 13283
    ...
    (gdb) info proc mappings
    ...
    (gdb) disassemble
    ...
    (gdb) info registers
    ...
    rip <instruction pointer>
    ...







