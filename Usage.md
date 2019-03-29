# How to Use Argh

First, you need to [install Argh](Installation). The examples below all assume you've installed Argh using [Composer](https://getcomposer.org).

## Your PHP CLI Script is Invoked

```
$ php myprogram.php -m 'Hello World!'
```

## Import Argh into your PHP CLI Script

Example for Composer installations:
```
include 'vendor/autoload.php';
```

Example for Phar Archive installations:
```
require_once 'argh.phar';
```

## Alias the Argh namespace (optional)

Creating aliases to the Argh classes that you want to use in your script, makes it convenient to reference them without using the `netfocusinc\argh' namesspace.

```
use netfocusinc\argh\Argh;
use netfocusinc\argh\StringParameter;
```

## Your Script Defines a Parameter for Each Option it Needs to Accept

In this example, we will define a single "message" parameter, using the StringParameter class. Argh defines different types of parameters to fill specific needs (e.g. booleans, strings, commands). Read more about [different types of parameters](Parameters)

```
// Create a new StringParameter
$messageParameter = StringParameter::createWithAttributes(
  [
    'name' => 'message',
    'flag' => 'm'
  ]
);

// Put the new parameter in an array
$params = array($messageCenter);
```

## Construct a New Argh Object Instance

Arghs constructor accepts an array of Parameters.

```
$argh = new Argh( $params );
```

## Ask Argh to Interpret Command Line Arguments

Call upon Argh's parse() function, passing it PHP's `$argv` array as its only argument.

```
$argh->parseArguments($argv);
```

## Shortcuts

You can combine instantiation and parsing in a single step with Argh's static `parse()` function.

```
$argh = Argh::parse($argv, $params);
```

## Access Run-Time Values of Your Options

After parsing command line arguments with Argh, they will be accessible from the Argh instance via either the `get()` function or as properties of the Argh object. Properties can be referenced by _name_ or _flag_.

```
echo $argh->get('message'); // Hello World!

echo $argh->message; // Hello World!

echo $argh->m; // Hello World!
```

# Handling Exceptions

Its a good idea to wrap your use of Argh inside a try/catch block to handle any exceptions that occur. Argh throws **ArghException** that can be caught and used to determine what happened while interpreting command line arguments.

```
include 'vendor/autoload.php';

use netfocusinc\argh\Argh;
use netfocusinc\argh\StringParameter;
use netfocusinc\argh\ArghException;

try
{
  $params = array(
    StringParameter::createWithAttributes(
      [
        'name' => 'message',
        'flag' => 'm'
      ]
    );
  );

  $argh = Argh::parse($argv, $params);
}
catch(ArghException $arghException)
{
  echo 'Caught: ' . $arghException->getMessage();
}
```