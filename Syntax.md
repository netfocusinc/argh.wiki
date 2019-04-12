# Command Line Argument Syntax

Argh comes preconfigured to understand lots of different types of command line arguments. Custom rules can be defined by their syntax and semantical meaning to fit your specific requirements.

See [Customizing Argh](Customizing) for more about using custom syntax.

# Interpreting Command Line Arguments

When Argh encounters text supplied as command line arguments, it checks the text against a set of predefined _Rules_. If the syntax of the command line arguments matches the pattern defined by a _Rule_, the text is further evaluated to confirm it makes semantical sense in the context of the _Parameters_ you have defined (when you instantiated Argh). If it does, this _Argument_ is matched with a _Parameter_.

# Predefined Syntax Rules

Argh uses 4 main types of command line syntax
1. [Hyphenated Flags](#1) `-x`
2. [Hyphenated Parameters](#2) `-file /path/to/somefile.txt`
3. [Double Hyphenated Parameters](#3) `--my-parameter=something`
4. [Unmarked Arguments](#4) (including flags, variables and commands)

## <a name='1'>1. Hyphenated Flags</a>

### Hyphenated Boolean Flag

`-v`

Used to set the value of a [BooleanParameter](/Parameters#BooleanParameter) to TRUE.

- You must define a BooleanParameter with a matching _flag_

### Hyphenated Multiple Boolean Flags 

`-xvf`

Used to set the values of multiple [BooleanParameters](/Parameters#BooleanParameter) to TRUE.

- You must define multiple BooleanParameter
- Each flag must match the _flags_ defined by a BooleanParameter

### Hyphenated Flag with Value

`-o /path/to/file.txt` (String)

Used to set the value of a parameter. Can be used with multiple Parameter types, including booleans, commands, integers, strings.

- Works with multiple Parameter types
- You must define a Parameter with a matching _flag_

### Hyphenated Flag with Quoted Value

`-m 'Hello World!`

Used to set the value of a [StringParameter](Parameters#StringParameter), especially if the desired value contains spaces or special characters.

- Define a StringParameter with a matching _flag_

### Hyphenated Flag with List

`-i [1, 2, 3]`

Used to set the value of a [ListParameter](Parameters#ListParameter).

- Define a ListParameter with a matching _flag_
- On the command line, wrap list values in brackets
- Separate list values with commas (spaces are optional)
- Lists can contain quoted values (e.g. `-m [Hello, 'Great Big World!']`)

## <a name='2'>2. Hyphenated Parameters</a>

### Hyphenated Boolean Parameter Name

`-verbose`

Used to set the value of a [BooleanParameter](Parameters#BooleanParameter) to TRUE.

- Define a BooleanParameter with matching _name_

### Hyphenated Parameter Name with Value

`-file /path/to/file.txt`

Used to set the value of a parameter. Can be used with multiple Parameter types, include booleans, integers, strings.

- Works with multiple Parameter types
- You must define a Parameter with a matching _flag_

## <a name='3'>3. Double Hyphenated Parameters</a>

### Double Hyphenated Boolean Parameter Name

`--verbose`

Used to set the value of a [BooleanParameter](Parameters#BooleanParameter) to TRUE.

- Define a BooleanParameter with matching _name_

### Double Hyphenated Parameter Name with Value

`--file=/path/to/file.txt` (String)

Used to set the value of a Parameter. Can be used with multiple Parameter types, including booleans, commands, integers and strings.

- Works with multiple Parameter types
- You must define a Parameter with a matching _name_
- On the command line, use an `=` between the Parameter _name_ and its value

### Double Hyphenated Parameter Name with Quoted Value

`--message='Hello World!'

Used to set the value of a [StringParameter](Parameters#StringParameter), especially when its desired value includes spaces or special characters.

- Define a StringParameter
- Parameter must have a matching _name_
- On the command line, wrap argument value with single quotes (double quotes are escaped by the shell)

### Double Hyphenated Parameter Name with List

`--ids=[1, 2, 3]`

Used to set the value of a [ListParameter](Parameters#ListParameter).

- Define a ListParameter with a matching _name_
- On the command line, wrap list values in brackets
- Separate list values with commas (spaces are optional)
- Lists can contain quoted values (e.g. `--message=[Hello, 'Great Big World!']`)

## <a name='4'>4. Unmarked Arguments</a>

Unmarked arguments are not delimited with any prefix (e.g. hyphens, or double hyphens)

### Unmarked Boolean Flag

`v`

Used to set the value of a [BooleanParameter](Parameters#BooleanParameter) to TRUE.

- Define a BooleanParameter
- Parameter must have a matching _flag_

### Unmarked Multiple Boolean Flags

`xvf`

Used to set the value of multiple [BooleanParameters](Parameters#BooleanParameter) to TRUE. This is a quick way to set multiple options at once.

- Define multiple BooleanParameters
- Each flag supplied on the command line, must match the _flag_ of a defined Parameter

### Commands

`help`

Used to set the value of a [CommandParameter](Parameters#CommandParameter). Commands define a set of available _options_. For an argument supplied on the command line to be interpreted as a command, the value of the argument must match one of the CommandParameter's _options_.

- Define a CommandParameter
- The CommandParameter should include a set of _options_
- On the command line, the argument must match one of the CommandParameter's _options_.

### Unmarked Variables

`somefile.txt`

Used to collect variable arguments, that do not match a specific named Parameter. This can be useful with input/output file names, and more.

- Define a [VariableParameter](Parameters#VariableParameter)
- On the command line, supply a variable argument without any prefix or parameter name.

# Custom Syntax Rules

Argh can also interpret command line arguments using [Custom Rules](Customizing) that you define.