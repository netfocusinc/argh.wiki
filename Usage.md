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
  0 => myprogram.php
  1 => -m
  2 => Hello World!
]
```

The `$argv[]` array can be used to directly access command line arguments in your PHP script. But this is awkward at best; in our example, retrieving the value for the `-m` argument would requiring knowing to access `$argv[2]`. If you want to your script to accept multiple options (in any order) you need a better solution.

### getopt()

The PHP native [getopt()](https://www.php.net/manual/en/function.getopt.php) function improves ease of access to command line arguments. The function accepts a simple list of "short" (e.g. -x) or "long" options to accept, and returns an array of (option,argument) pairs, where the _option_ corresponds to one of the options you specified, and the _argument_ corresponds to a value entered on the command line.

This is a lot more useful than directly accessing the `$argv` array, however it is still limited in its usefulness. It strictly limits the format that command line arguments must be entered, or it won't work. 

## Argh!

Similarly to using `getopt()`, when you use Argh you specify the _options_ that you want your PHP CLI script to accept.

### Parameters

Argh uses the name _Parameters_ to refer to these options. Parameters can take on many types. There are parameters for boolean values, strings, lists, etc. Parameters are **named** (e.g. "message") and can have **flags** (e.g. -m) and **default** values.

Example:
```
// Construct a new String parameter for a "message" option
$message = StringParameter::createWithAttributes([
    'name' => 'message',
    'flag' => 'm',
    'default' => 'Default Message'
  ]
);
```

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

## More Options

Argh introduces new concepts like boolean parameters, lists, commands. It allows you to define default values for parameters or restrict the values of a parameter to a pre-defined set of options. Arguments can be specified on the command line in any order.

# How to Use

First, you need to [install Argh](Installation). Then, import Argh in your PHP CLI script. This process differs a bit depending on the install method you choose. The examples below all assume you've installed Argh using [Composer](https://getcomposer.org).

## Your PHP CLI Script is Invoked

```
$ php myprogram.php -m 'Hello World!'
```

## Your Script Defines a Parameter for Each Option it Needs to Accept

```
<?php


```

