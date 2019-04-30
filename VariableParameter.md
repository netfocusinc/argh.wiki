# Variable Parameters

Variable parameters are a special type of parameter that are used to capture unmarked options. Unmarked options are command line arguments that are not prefixed by any flag or option name.

An instance of Argh can only have a single VariableParameter. When your CLI script is executed, any command line options that do not match another named Parameter, will be assigned to a VariableParameter.

Variable parameters always return their values as arrays. If multiple unmarked options are given on the command line, each value will be an element of the array.

## Creating Variable Parameters

Variable parameters are unnamed (and have no flags). Use the `create` method of VariableParameter to create an instance.

```
VariableParameter::create();
```

## Fetching the Value of a VariableParameter

Use Argh's `variables()` method to access the values of any unmarked options.

Variable parameters always return their values in an array. This is to accommodate the fact that a VariableParameter can have multiple values.

```
$argh->variables();
```

## Example Using Variable Parameter

```
$argh = new Argh(
  [
    VariableParameter::create()
  ]
);

$argh->parseArguments($argv);

foreach( $argh->variables() as $variable ) {
  echo $variable . PHP_EOL;
}
```

### Example Output

```
$ php variables.php something 'something else' 'and another thing'
something
something else
and another thing
```