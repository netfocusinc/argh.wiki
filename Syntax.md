# Command Line Argument Syntax

Argh comes preconfigured to understand lots of different types of command line arguments. Custom rules can be defined by their syntax and semantical meaning to fit your specific requirements.

See [Customizing Argh](Customizing) for more about using custom syntax.

# Interpreting Command Line Arguments

When Argh encounters text supplied as command line arguments, it checks the text against a set of predefined _Rules_. If the syntax of the command line arguments matches the pattern defined by a _Rule_, the text is further evaluated to confirm it makes semantical sense in the context of the _Parameters_ you have defined (when you instantiated Argh). If it does, this _Argument_ is matched with a _Parameter_.

# Predefined Syntax Rules

### Hyphenated Boolean Flag

Example: `-v`

Purpose: Used to set the value of a [BooleanParameter](/Parameters#BooleanParameter) to TRUE.

How to Use:
- You must define a BooleanParameter
- The BooleanParameter must define a _flag_

### Hyphenated Multiple Boolean Flags 

Example: `-xvf`

Used to set the values of multiple [BooleanParameters](/Parameters#BooleanParameter) to TRUE.

How to Use:
- You must define multiple BooleanParameter
- Each flag must match the _flags_ defined by a BooleanParameter

### Hyphenated Flag with Value

Example: `-o /path/to/file.txt`

Used to set the value of a parameter
