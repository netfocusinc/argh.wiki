# Using Argh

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

Similarly to using `getopt()`, when you use Argh you specify the _options_ that you want your PHP CLI script to accept. Argh uses the name _Parameters_ to refer to these options. Parameters can take on many types. There are parameters for boolean values, strings, lists, etc. Parameters are **named** (e.g. "message") and can have **flags** (e.g. -m) and **default** values.


