# Command Parameters

CommandParameter's are used to implement scripts that need a _command_ option (e.g. `status`, `commit`). CommandParameters are a lot like [StringParameters](StringParameters), except that they require _options_.

When creating a CommandParameter, you must specify _options_ for the command. Options are simply a list of valid values that the command can take at run-time.

On the command line, values for CommandParameters can be set *without specifying the command name*, simply by including any of the valid _options_ for the command. `$ php myscript.php status`

## Example Using Command Parameter

```
$argh = new Argh(
  [
    CommandParameter::createWithAttributes(
      [
        'name' => 'cmd',
        'flag' => 'c',
        'required' => FALSE,
        'options' => ['help','add','subtract'],
        'description' => 'A command to run'
      ]
    )
  ]
);

$argh->parseArguments($argv);

switch($argh->cmd) {

  case 'add':
    echo '1+1=2' . PHP_EOL;
    break;

  case 'substract':
    echo '1-1=0' . PHP_EOL;
    break;

  case 'help':

  default:
    echo $argh->usage();
}
```

### Example Output

```
$ php myscript.php help
Usage: myscript.php

COMMANDS:
help
add
subtract

$ php myscript.php add
1+1=2

$ php myscript.php subtract
1-1=0
```

### Command Line Syntax

Command Parameters can be set using command line options with any of usual syntax, including just listing a valid _option_ for the command.

```
$ php myscript.php help
$ php myscript.php --cmd=help
$ php myscript.php -cmd help
$ php myscript.php -c help
```