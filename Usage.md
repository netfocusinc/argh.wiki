# How to Use Argh

## Install Argh

First, you need to [install Argh](Installation), using Composer or our [Phar Archive](https://github.com/netfocusinc/argh/releases)

## Your PHP CLI Script is Invoked

In the following example:
- Your PHP CLI script is invoked with the `php` binary
- A _message_ option is included as a command line argument (using a single character "m" flag)
- The value of the _message_ is `Hello World!`

```
$ php myprogram.php -m 'Hello World!'
```

## Import Argh into your PHP CLI Script

For Composer installations:
```
include 'vendor/autoload.php';
```

For Phar Archive installations:
```
require_once 'argh.phar';
```

## Alias the Argh namespace (optional)

Creating aliases to the Argh classes that you want to use in your script, makes it convenient to reference them without repeating the `netfocusinc\argh` namespace.

```
use netfocusinc\argh\Argh;
use netfocusinc\argh\StringParameter;
```

## Define a Parameter for Every Option

In this example, we will define a single _message_ `Parameter`, using the `StringParameter` class. 

Argh defines different types of Parameters to fill specific needs (e.g. booleans, strings, commands). Read more about [different types of parameters](Parameters)

```
// Create a new StringParameter
$messageParameter = StringParameter::createWithAttributes(
  [
    'name' => 'message',
    'flag' => 'm',
    'required' => FALSE,
    'description' => 'A message to echo'
  ]
);
```

## Construct a New Argh Instance

Argh's constructor accepts an array of Parameters.

```
$argh = new Argh( [$messageParameter] );
```

## Ask Argh to Interpret Command Line Arguments

Call upon Argh's `parseArguments()` function, passing it PHP's `$argv` array as its only argument.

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