## <a name='BooleanParameter'>1. Boolean Parameters</a>

BooleanParameter's are used anywhere you need a TRUE or FALSE option, such as enabling _verbose_ output, or putting your script into a _debug_ mode.

Generally, a boolean option always starts out FALSE. If you don't specify otherwise, a BooleanParameter will always default to FALSE.

Boolean options can be set (that is to say, their value is changed from FALSE to TRUE), by referencing their parameter name (or flag) in a command line option. You do not need to provide a value for boolean options on the command line to set their value to TRUE.

Any of the following command line options will result in a TRUE value for a boolean parameter.

- `--verbose`
- `-verbose`
- `-v`
- `v`

The value of a boolean option can also be set explicitly. Any value interpreted as "not false" will result in a TRUE value for a boolean parameter.

- `--verbose=true`
- `-verbose Y`
- `-v 1`

The following command line options are interpreted as FALSE. 

- `0`
- `false`
- `False`
- `FALSE`
- `off`
- `Off`
- `OFF`

### Example Using Boolean Parameter

```
$argh = new Argh(
  [
    BooleanParameter::createWithAttributes(
      [
        'name' => 'debug',
        'flag' => 'd',
        'description' => 'Print a helpful message'
      ]
  ]
);

$argh->parseArguments($argv);

if($argh->debug) {
  echo 'This script does not do anything useful.' . PHP_EOL;
}
```