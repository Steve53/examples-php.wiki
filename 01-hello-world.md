View the [source code](/Steve53/examples-php/blob/master/01-hello-world/hello-world.php).

Run at the command line:

    php hello-world.php

Run under the debugger:

    phpdbg hello-world.php

Prints some Hello messages using the
[echo](http://php.net/manual/en/function.echo.php)
and
[print](http://php.net/manual/en/function.print.php)
commands.

    <?php 
    echo "Hello Steve\n";
    print "Hello Perry\n";
    echo "Hello", " World", "\n";
    print "Hi " . " Planet\n";
    ?>

Debugging

    phpdbg hello-world.php
    [Welcome to phpdbg, the interactive PHP debugger, v0.4.0]
    ...
    phpdbg> break hello-world.php:2
    [Breakpoint #0 added at /home/steve/examples-php/01-hello-world/hello-world.php:2]

    phpdbg> run
    [Breakpoint #0 at /home/steve/examples-php/01-hello-world/hello-world.php:2, hits: 1]
     00001: <?php 
    >00002: echo "Hello Steve\n";
     00003: print "Hello Perry\n";
     00004: echo "Hello", " World", "\n";

    phpdbg> step
    Hello Steve
    [L3       0x7f47e906f9c0 ZEND_PRINT ...
     00002: echo "Hello Steve\n";
    >00003: print "Hello Perry\n";
     00004: echo "Hello", " World", "\n";
     00005: print "Hi" . " Planet\n";

In another termimal:

    ps -C phpdbg
    PID TTY          TIME CMD
    6575 pts/1    00:00:00 phpdbg

    sudo gdb -p 6575
    ...
    Attaching to process 6575
    Reading symbols from /usr/local/bin/phpdbg...done.
    Reading symbols from /lib/x86_64-linux-gnu/libresolv.so.2...
    Reading symbols from /usr/lib/debug//lib/x86_64-linux-gnu/libresolv-2.19.so...done.
    ...
    Reading symbols from /usr/lib/x86_64-linux-gnu/libxml2.so.2...(no debugging symbols found)...done.
    ...

    (gdb) info proc mappings
    process 6575
    Mapped address spaces:

          Start Addr           End Addr       Size     Offset objfile
            0x400000           0xbf3000   0x7f3000        0x0 /usr/local/bin/phpdbg
            0xdf3000           0xe85000    0x92000   0x7f3000 /usr/local/bin/phpdbg
            0xe85000           0xe8e000     0x9000   0x885000 /usr/local/bin/phpdbg
            0xe8e000           0xeaa000    0x1c000        0x0 
           0x2a16000          0x2ba2000   0x18c000        0x0 [heap]
      0x7f47e750b000     0x7f47e7bed000   0x6e2000        0x0 /usr/lib/locale/locale-archive
      0x7f47e7bed000     0x7f47e7c0e000    0x21000        0x0 /lib/x86_64-linux-gnu/liblzma.so.5.0.0
      ...
      0x7f47e909d000     0x7f47e909e000     0x1000        0x0 
      0x7fffeec6f000     0x7fffeec90000    0x21000        0x0 [stack]
      0x7fffeedfe000     0x7fffeee00000     0x2000        0x0 [vdso]
      0xffffffffff600000 0xffffffffff601000     0x1000        0x0 [vsyscall]







