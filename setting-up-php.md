## Before you install PHP and Composer

    sudo apt-get install build-essential
    sudo apt-get install libsml2-dev
    sudo apt-get install libcurl4-openssl-dev pkg-config (Composer needs Open SSL.

[Open SSL issue](https://github.com/kasparsd/php-7-debian/issues/1)

## Install Composer

    curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
    ...
    Composer successfully installed to: /usr/local/bin/composer

## Download PHP 5 source code.

* [http://php.net/downloads.php](http://php.net/downloads.php)
* [http://www.thegeekstuff.com/2008/07/instruction-guide-to-install-php5-from-source-on-linux/](http://www.thegeekstuff.com/2008/07/instruction-guide-to-install-php5-from-source-on-linux)
* [http://phpdbg.com/docs](http://phpdbg.com/docs)

## Extract

    bzip2 -d php-5.x.x.tar.bz2
    tar xvf php-5.x.x.tar

## Configure, build, and install

Create Makefile:

    ./configure --enable-phpdbg --with-openssl

https://github.com/kasparsd/php-7-debian/issues/1

Run Makefile from the beginning. This builds binary files:

    make

Check to see whether make succeeded:

    make test

Run Makefile, starting at the install section. This copies binary files to their final locations:

    make install

    Installing shared extensions: /usr/local/lib/php/extensions/no-debug-non-zts-20131226/
    Installing PHP CLI binary: /usr/local/bin/
    ...
    Installing phpdbg binary: /usr/local/bin/
    ...
    Installing PHP CGI binary: /usr/local/bin/
    ...

    You may want to add: /usr/local/lib/php to your php.ini include_path
    /home/stevepe/php-7.0.2/build/shtool install -c ext/phar/phar.phar /usr/local/bin
    ln -s -f phar.phar /usr/local/bin/phar
    Installing PDO headers:          /usr/local/include/php/ext/pdo/





