# Integer Parameters

IntegerParameters are used for options with integer values (e.g. 1, 2, 3).

These parameters are useful for scripts that accept ID numbers, or use a numeric value for internal settings (e.g. controlling the verbosity of debug messages).

On the command line, IntegerParameters must be set to a valid integer. Attempting to set a non-integer value will result in an exception.

## Example Using Integer Parameter

```
$argh = new Argh(
  [
    IntegerParameter::createWithAttributes(
      [
        'flag' => 'x',
        'name' => 'x_var',
        'default' => 0,
        'description' => 'An number to sum with y'
      ]
    ),
    IntegerParameter::createWithAttributes(
      [
        'flag' => 'y',
        'name' => 'y_var',
        'default' => 0,
        'description' => 'An number to sum with x'
      ]
    )
  ]
);

$argh->parseArguments($argv);

echo $argh->x . '+' . $argh->y . '=' . ($argh->x + $argh->y) . PHP_EOL;
```

### Example Output

```
$ php myscript.php
0+0=0

$ php myscript.php --x=6 --y=3
6+3=9
```