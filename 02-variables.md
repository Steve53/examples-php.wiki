View the [source code](/Steve53/examples-php/blob/master/02-variables/variables.php).

Run at the command line:

    php variables.php

Run under the debugger:

    phpdbg variables.php

Demonstrates assigning values to variables and printing the values.

    <?php 
    $name = "Steve";
    $age = 62;
    $dates = array("March 28", "March 30", "April 4");
    $people = array("Steve"=>"63", "Nick"=>23); 
    $name = "Bob";
    ...
    ?>

Types include:

* [String](http://php.net/manual/en/language.types.string.php)
* [Integer](http://php.net/manual/en/language.types.integer.php)
* [Array](http://php.net/manual/en/language.types.array.php)
* [Associative Array](http://php.net/manual/en/language.types.array.php)

Debugging

    phpdbg variables.php
    ...
    phpdbg> break variables.php:3
    [Breakpoint #1 added at /home/steve/examples-php/02-variables/variables.php:3]
    phpdbg> run
    [Breakpoint #1 at /home/steve/examples-php/02-variables/variables.php:3, hits: 1]
     00002: 
    >00003: $name = "Steve";
     00004: $age = 62;
     00005: $dates = array("March 28", "March 30", "April 4");
    phpdbg> s
    ...
    /steve/examples-php/02-variables/variables.php]
     00006: $people = array("Steve"=>"63", "Nick"=>23); 
    >00007: $name = "Bob";
     00008: 
     00009: echo $name, " is ", $age, "\n";
    phpdbg> ev $name
    Steve
    phpdbg> s
    [L9       0x7fb3a6b06ae8 ZEND_ECHO ...
     00008: 
    >00009: echo $name, " is ", $age, "\n";
     00010: print $name . " is " . $age . "\n";
     00011: 
    phpdbg> ev $name
    Bob

In another termimal:

    ps -C phpdbg
    PID TTY          TIME CMD
    6972 pts/1    00:00:00 phpdbg

    gdb -p 69722
    ...
    info proc mappings
    Mapped address spaces:

          Start Addr           End Addr       Size     Offset objfile
            0x400000           0xbf3000   0x7f3000        0x0 /usr/local/bin/phpdbg
            0xdf3000           0xe85000    0x92000   0x7f3000 /usr/local/bin/phpdbg
            0xe85000           0xe8e000     0x9000   0x885000 /usr/local/bin/phpdbg
            0xe8e000           0xeaa000    0x1c000        0x0 
           0x1c0f000          0x1d9b000   0x18c000        0x0 [heap]
      ...

    







