View the [source code](/Steve53/examples-php/blob/master/05-branches/branches.php).

Run at the command line:

    php branches.php

Run under the debugger:

    phpdbg branches.php

Demonstrates if, elseif, and switch.

    if($age <= 12) {
      $price = 5;
    } elseif($age < 21) {
      $price = 8;
    } else {
      $price = 10;
    }

    switch($season) {
      case "summer":
        print "Go to the beach.\n";
        break;

[Control Structures](http://php.net/manual/en/language.control-structures.php)

[elseif](http://php.net/manual/en/control-structures.elseif.php)

[switch](http://php.net/manual/en/control-structures.switch.php)


