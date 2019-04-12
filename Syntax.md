# Command Line Argument Syntax

Argh comes preconfigured to understand lots of different types of command line arguments. Custom rules can be defined by their syntax and semantical meaning to fit your specific requirements.

See [Customizing Argh](Customizing) for more about using custom syntax.

# Interpreting Command Line Arguments

When Argh encounters text supplied as command line arguments, it checks the text against a set of predefined _Rules_. If the syntax of the command line arguments matches the pattern defined by a _Rule_, the text is further evaluated to confirm it makes semantical sense in the context of the _Parameters_ you have defined (when you instantiated Argh). If it does, this _Argument_ is matched with a _Parameter_.

# Predefined Syntax Rules

Argh uses 4 main types of command line syntax
- Hyphenated Flags `-x`
- Hyphenated Parameters `-file`
- Double Hyphenated Parameters `--my-parameter=something`
- Unmarked Arguments (including flags, variables and commands)

## Hyphenated Flags

### Hyphenated Boolean Flag

**Example:** `-v`

**Purpose:** Used to set the value of a [BooleanParameter](/Parameters#BooleanParameter) to TRUE.

**How to Use:**
- You must define a BooleanParameter with a matching _flag_

### Hyphenated Multiple Boolean Flags 

**Example:** `-xvf`

**Purpose:** Used to set the values of multiple [BooleanParameters](/Parameters#BooleanParameter) to TRUE.

**How to Use:**
- You must define multiple BooleanParameter
- Each flag must match the _flags_ defined by a BooleanParameter

### Hyphenated Flag with Value

**Examples:**
- `-o TRUE` (Boolean)
- `-o 3` (Integer)
- `-o /path/to/file.txt` (String)

**Purpose:** Used to set the value of a parameter. Can be used with multiple Parameter types, including booleans, commands, integers, strings.

**How to Use:**
- Works with multiple Parameter types
- You must define a Parameter with a matching _flag_

### Hyphenated Flag with Quoted Value

**Example:** `-m 'Hello World!`

**Purpose:** Used to set the value of a [StringParameter](Parameters#StringParameter), especially if the desired value contains spaces or special characters.

**How to Use:**
- Define a StringParameter with a matching _flag_

### Hyphenated Flag with List

**Example:** `-i [1, 2, 3]`

**Purpose:** Used to set the value of a [ListParameter](Parameters#ListParameter).

**How to Use:**
- Define a ListParameter with a matching _flag_
- On the command line, wrap list values in brackets
- Separate list values with commas (spaces are optional)
- Lists can contain quoted values (e.g. `-m [Hello, 'Great Big World!']`)

## Hyphenated Parameters

### Hyphenated Boolean Parameter Name

**Example:** `-verbose`

**Purpose:** Used to set the value of a [BooleanParameter](Parameters#BooleanParameter) to TRUE.

**How to Use:**
- Define a BooleanParameter with matching _name_

### Hyphenated Parameter Name with Value

**Example:** `-file /path/to/file.txt`

**Purpose:** Used to set the value of a parameter. Can be used with multiple Parameter types, include booleans, integers, strings.

**How to Use:**
- Works with multiple Parameter types
- You must define a Parameter with a matching _flag_

## Double Hyphenated Parameters

### Double Hyphenated Boolean Parameter Name

**Example:** `--verbose`

**Purpose:** Used to set the value of a [BooleanParameter](Parameters#BooleanParameter) to TRUE.

**How to Use:**
- Define a BooleanParameter with matching _name_

### Double Hyphenated Parameter Name with Value

**Examples:**
- `--verbose=TRUE` (Boolean)
- `--log-level=3` (Integer)
- `--file=/path/to/file.txt` (String)

**Purpose:** Used to set the value of a Parameter. Can be used with multiple Parameter types, including booleans, commands, integers and strings.

**How to Use:**
- Works with multiple Parameter types
- You must define a Parameter with a matching _name_
- On the command line, use an `=` between the Parameter _name_ and its value

### Double Hyphenated Parameter Name with Quoted Value

**Example:** `--message='Hello World!'

**Purpose:** Used to set the value of a [StringParameter](Parameters#StringParameter), especially when its desired value includes spaces or special characters.

### Double Hyphenated Parameter Name with List

**Example:** `--ids=[1, 2, 3]`

**Purpose:** Used to set the value of a [ListParameter](Parameters#ListParameter).

**How to Use:**
- Define a ListParameter with a matching _name_
- On the command line, wrap list values in brackets
- Separate list values with commas (spaces are optional)
- Lists can contain quoted values (e.g. `--message=[Hello, 'Great Big World!']`)

## Unmarked Arguments

Unmarked arguments are not delimited with any prefix (e.g. hyphens, or double hyphens)

### Unmarked Boolean Flags

**Example:** `v`

**Purpose:** Used to set the value of a [BooleanParameter](/Parameters#BooleanParameter) to TRUE.

**How to Use:**
- You must define a BooleanParameter with a matching _flag_