# Parameters

Parameters are the command line options that you want your PHP CLI script to be able to accept. When coding your CLI script, you define a Parameter for every option you might need. When your script is executed, command line arguments may or may not be provided by the user.

When a user executes your script, the arguments they supply on the command line are interpreted, using Argh's built in [Syntax](Syntax), or [Custom Syntax](Customizing). The argument values supplied on the command line, become the values of the Parameters you define.

**Example:**

Your CLI script needs to accept an option for `logfile`, so when using Argh you define a Parameter named _logfile_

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

## Types of Parameters

Argh provides different types of parameters for different purposes including

1. [Booleans](#BooleanParameter)
2. [Commands](#CommandParameter)
3. [Integers](#IntegerParameter)
4. [Lists](#ListParameter)
5. [String](#StringParameter)
6. [Variables](#VariableParameter)

# <a name='BooleanParameter'>1. Boolean Parameters</a>


# <a name='CommandParameter'>2. Command Parameters</a>

# <a name='IntegerParameter'>3. Integer Parameters</a>

# <a name='ListParameter'>4. List Parameters</a>

# <a name='StringParameter'>5. String Parameters</a>

# <a name='VariableParameter'>6. Variable Parameters</a>
