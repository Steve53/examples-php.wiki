View the [source code](/Steve53/examples-php/blob/master/08-web-hello/index.php).

Run as a local server:

    php -S localhost:8080 -t .

Run as a local server under the debugger:

    phpdbg -S localhost:8080 -t .

In a browser:

    localhost:8080
    localhost:8080/goodbye
    localhost:8080/info?name=Steve
    localhost:8080/other

A simple web app, that provides handlers for three routes:
"/", "/goodbye", and "/info".

    switch( parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH)  ){
      case "/":
        print "Hello (08-web-hello)";
        break;
      case "/goodbye":
        print "Goodbye (08-web-hello).";
        break;
      ...

The
[$_SERVER variable](http://php.net/manual/en/reserved.variables.server.php)
is an assoiative array that contains name/value pairs passed to
us by the web server.

$&#95;SERVER['REQUEST&#95;URI'] is the request URI, including parameters.
The
[parse_url](http://php.net/manual/en/function.parse-url.php)
function gives us the URL path without the parameters.

The root of this web app is the current directory, and the directory
has only one file: index.php. Note that there are no subdirectories.
For example, there is no goodbye directory. This means that all requests
wind up executing our one index.php file.

In index.php, the switch statement writes one of four possible response
bodies, depending on the URL path of the request.

The handler for the "/info" route lists:

* The name/value pairs in $_SERVER
* The parameters of the request URI
* The environment variables

.

    $keys = array_keys($_SERVER);
    foreach($keys as $k) {
      print $k . "=>" . $_SERVER[$k]  . "<br>";
    }
    ...





