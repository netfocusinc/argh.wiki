# Installing Argh

Argh can be installed with [Composer](https://getcomposer.org) or as a [Phar Archive](https://www.php.net/manual/en/phar.using.intro.php). Using Composer is the preferred method. If you haven't started using Composer yet, it's time to give it a try. The effort required to learn Composer is well worth it!

## Composer Installation

This assumes you have already installed Composer. If you are new to Composer, see [Getting Started with Composer](https://getcomposer.org/doc/00-intro.md).

```
$ composer require netfocusinc/argh

$ php vendor/netfocusinc/argh/bin/argh.php about
Argh! by Benjamin Hough, Net Focus Inc.
```

## Basic Usage with Composer Installation

**Your PHP CLI script is invoked with command line arguments**

```
$ php myprogram.php --message='Hello World!'
```

**Use Argh in your PHP script to interpret command line arguments**

```
<?php

// Include the Composer generated autoload
include 'vendor/autoload.php';

// Create aliases from Argh's namespace
use netfocusinc\argh\Argh;
use netfocusinc\argh\StringParameter;

// Create a new Argh instance
$argh = new Argh(
  [
    StringParameter::createWithAttributes( [ 'name' => 'message' ] )
  ]
);


// PHP auto registers the $argv array with any command line arguments used to invoke your script

// Argh interprets PHP's $argv array using the Parameters you defined
$argh->parse($argv);

// Access the run-time values of command line arguments
echo $argh->message; // Hello World!
```

## Phar Archive Installation

- Download the latest [Argh Phar Archive](https://github.com/netfocusinc/argh/releases).
- Save argh.phar somewhere in your `include_path`

```
$ cd path/to/argh
$ php argh.phar about
Argh! by Benjamin Hough, Net Focus Inc.
```

## Basic Usage with Phar Archive Installation

**Your PHP CLI script is invoked with command line arguments**

```
$ php myprogram.php --message='Hello World!'
```

**Use Argh in your PHP script to interpret command line arguments**

```
<?php

// Require Argh Phar Archive
require_once 'argh.phar';

// Create aliases from Argh's namespace
use netfocusinc\argh\Argh;
use netfocusinc\argh\StringParameter;

// Create a new Argh instance
$argh = new Argh(
  [
    StringParameter::createWithAttributes( [ 'name' => 'message' ] )
  ]
);

// PHP auto registers the $argv array with any command line arguments used to invoke your script

// Argh interprets PHP's $argv array using the Parameters you defined
$argh->parse($argv);

// Access the run-time values of command line arguments
echo $argh->message; // Hello World!
```