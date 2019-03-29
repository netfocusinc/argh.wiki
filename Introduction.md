# Argh! 101

## Purpose

Argh is useful whenever you are programming a PHP CLI script, and want to be able to accept command line arguments to your program. Example: `$ php myprogram.php -m 'Hello World!'`

## Background

### $argv

When a PHP command line interface (CLI) script is executed. PHP automatically registers the `$argv[]` array to contain all the characters entered on the command line (after the "php"). Example: `myprogram.php -m 'Hello World!'`

Each element of the `$argv[]` array contains a "word" (or token) from the command line string.

Example: 
```
$argv[
  0 => myprogram.php,
  1 => -m,
  2 => Hello World!
]
```

The `$argv[]` array can be used to directly access command line arguments in your PHP script. But this is awkward at best; in our example, retrieving the value for the `-m` argument would requiring knowing to access `$argv[2]`. If you want to your script to accept multiple options (in any order) you need a better solution.

### getopt()

The PHP native [getopt()](https://www.php.net/manual/en/function.getopt.php) function improves ease of access to command line arguments. The function accepts a simple list of "short" (e.g. -x) or "long" options to accept, and returns an array of option=argument pairs, where the _option_ corresponds to one of the options you specified, and the _argument_ corresponds to a value entered on the command line.

This is a lot more useful than directly accessing the `$argv` array, however it is still limited in its usefulness. It strictly limits the format that command line arguments must be entered, or it won't work. 

## Argh!

Argh allows you more control and more options over how your CLI script can handle command line arguments. 

Some of the things you can do with Argh include:
- Accept all different types of syntax for arguments
- Use _unmarked_ arguments (e.g. no dashes required)
- Boolean options that can be switched on/off with flags (e.g. `d` `-d` `-debug`)
- Use multiple boolean flags together, with or without dashes (e.g. `-xvf` or `xvf`)
- Accept lists of values (e.g. `--ids=[1,22,45,67]`)
- Define default values for parameters, when none is given on the command line
- Handle _commands_ (e.g. `help` or `anything`)
- Accept _unmarked_ variables without dashes or option names (e.g. `$ php myprogram.php hello`)
- Create _usage_ guide for your CLI script with `$argh->usage()`

Similarly to using `getopt()`, when you use Argh you specify the _options_ that you want your PHP CLI script to accept. When using Argh, this is accomplished with _Parameters_.

### Parameters

Argh uses the concept of a **Parameter** to refer to the _options_ a CLI script can accept as command line arguments. Parameters can take on many types. There are parameters for boolean values, strings, ints, lists, commands, variables. Parameters are _named_ (e.g. "message") and can have _flags_ (e.g. -m) and _default_ values. They can also have a _description_ that is used to create a _usage_ guide with `$argh->usage()`.

Example:
```
// Construct a new String parameter for a "message" option
$message = StringParameter::createWithAttributes([
    'name' => 'message',
    'flag' => 'm',
    'default' => 'No Ideas?',
    'description' => 'A message to echo'
  ]
);
```

More about Argh [Parameters](Parameters).

### Language Rules

Argh uses a language composed of _Rules_ that help it to interpret the contents of PHP's `$argv[]` array.

Each rule defines the syntax for a different style of command line argument. Argh understands lots of different styles of command line syntax, and allows you to define your own custom styles to fit your needs.

Examples:
```
xvf
-m 'Hello World!'
-force
-ids [18,22,45]
--log=/path/to/somewhere
help
```
### Interprets Command Line Arguments

Argh interprets PHP's `$argv[]` array using the _Parameters_ you define, and makes the values of these parameters available to your script at run-time via convenient object syntax.

Example:
```
$argh->m

$argh->message

if($argh->f)

foreach($argh->ids)
```

## Argh in Action

The following is an example of how Argh might be used in a real world PHP CLI script. This example assumes Argh was installed with Composer.

```
<?php
/* myprogram.php */

include 'vendor/autoload.php';

use netfocusinc\argh\Argh;
use netfocusinc\argh\ArghException;
use netfocusinc\argh\BooleanParameter;
use netfocusinc\argh\CommandParameter;
use netfocusinc\argh\StringParameter;

try
{
  // Construct a new Argh and define parameters
  $argh = new Argh(
    [
      BooleanParameter::createWithAttributes(
        [
          'name'=>'verbose',
          'flag'=>'v',
          'default'=>FALSE,
          'description'=>'Print more detailed messages'
        ]
      ),
      CommandParameter::createWithAttributes(
        [
          'name'=>'command',
          'flag'=>'c',
          'default'=>'help',
          'options'=>['about','help','shout']
        ]
      ),
      StringParameter::createWithAttributes(
        [
          'name'=>'message',
          'flag'=>'m',
          'default'=>'TYPE A MESSAGE!',
          'description'=>'A message to SHOUT'
        ]
      ),    
    ]
  );

  // Let Argh interpret command line arguments
  $argh->parseArguments($argv);

  // Extra verbose message
  if($argh->verbose) echo 'Command: ' . $argh->command . PHP_EOL;
  if($argh->verbose) echo 'Message: ' . $argh->message . PHP_EOL;

  switch($argh->command)
  {
    case 'about':
      echo 'Argh! Example v1.0.0 by Me' . PHP_EOL;
      break;
    case 'help':
      echo $argh->usage();
      break;
    case 'shout':
      echo $argh->message . PHP_EOL;
      break;
    default:
      echo 'Try $ php myprogram.php help' . PHP_EOL;
  }

}
catch(Exception $arghException)
{
  echo $arghException->getMessage() . PHP_EOL;
  echo $argh->usage() . PHP_EOL;
}

```

## Example Output

```
$ php myprogram.php
? Try: php myprogram.php help
```

```
$ php myprogram.php help
Usage: myprogram.php

COMMANDS:
about
help
shout

OPTIONS:
-m    --message    A message to SHOUT
-v    --verbose    Print more detailed messages 
```

```
$ php myprogram.php shout
TYPE A MESSAGE!
```

```
$ php myprogram.php shout -m 'Hello World!'
Hello World!
```

```
$ php myprogram.php about
Argh! Example v1.0.0 by Me
```
