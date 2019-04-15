# Parameters

Parameters are the command line options that you want your PHP CLI script to be able to accept. When coding your CLI script, you define a Parameter for every option you might need. When a user executes your script, the arguments they supply on the command line are interpreted, using Argh's built in [Syntax](Syntax), or [Custom Syntax](Customizing). You can then reference these argument values by their Parameter names.

**Example:**

Your CLI script needs to accept an option for `logfile`, so when using Argh you define a Parameter named _logfile_.

```
$argh = new Argh(
  [
    StringParameter::createWithAttributes(
      [
        'name' => 'logfile',
        'flag' => 'f',
        'default' => './log.txt'
      ]
  ]
);
```

When your script is executed on the command line using an option for _logfile_, the value supplied on the command line, becomes the value of the corresponding Parameter.

`$ php myscript.php -logfile somefile.txt`

Back in your CLI script, you can access the run-time value of the _logfile_ Parameter.

```
// Sometime after $argh->parseArguments($argv)

$argh->logfile; // somefile.txt

$argh->get('logfile') // somefile.txt

$argh->f; // somefile.txt
```

If your CLI program is executed without providing a _logfile_ option, the value of the corresponding Parameter will use its _default_ (when one was defined).

# Creating Parameters

Select the [type of parameter](Parameters#types) to use, and call its static `createWithAttributes()` function. This function accepts an associative array of attributes and returns a (subtype of) Parameter.

```
$logfileParameter = StringParameter::createWithAttributes(
  [
    'name' => 'logfile',
    'flag' => 'f',
    'default' => './log.txt',
    'description' => 'A file to write log messages to'
    'required' => FALSE
  ]
);
```

# Parameter Attributes

Every parameter can have the following attributes

**`name`** : string

- Command line options are set using a parameters name. `--message = 'Hello World!'`
- Access to a parameters value is available by referring to this name. `$argh->message`
- Thoughtfully chosen _names_ will help to self document the purpose of a parameter in your script

**`flag`** : char

- Provides a shorthand for setting command line options. E.g. `-m 'Hello World!'`
- Access to a parameter's value is a available by referring to this flag. `$argh->m`
- Using a parameters _name_ to access its value increases your scripts readability

**`required`** : bool

- Use required parameters to designate options that are necessary for your CLI script
- Argh will throw an `ArghException` when a `required` parameter is left out of command line options

**`default`** : mixed

- The default value for a parameter.
- Useful in situations where a option is not supplied on the command line.

**`description`** : string

- Leveraged by Argh's `usage()` function to create command line instructions for users of your CLI script.

**`options`** : array

- An array of valid options that your parameter can assume.
- Used by [Command Parameters](Parameters#CommandParameter) to define the acceptable set of commands.
- Can be used to limit the range of valid values of any Parameter.

# <a name='types'>Types of Parameters</a>

Argh provides the follow 6 different types of parameters:

1. [Booleans](#BooleanParameter)
2. [Commands](#CommandParameter)
3. [Integers](#IntegerParameter)
4. [Lists](#ListParameter)
5. [String](#StringParameter)
6. [Variables](#VariableParameter)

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


## <a name='CommandParameter'>2. Command Parameters</a>

## <a name='IntegerParameter'>3. Integer Parameters</a>

## <a name='ListParameter'>4. List Parameters</a>

## <a name='StringParameter'>5. String Parameters</a>

## <a name='VariableParameter'>6. Variable Parameters</a>


