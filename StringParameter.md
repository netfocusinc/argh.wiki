# String Parameters

String Parameters are general purpose parameters, whos value can be set to any valid string (including numeric string, etc).

On the command line, String Parameters can be contained inside single quotes to include spaces, or special characters.

## Example Using String Parameter

```
$argh = new Argh(
  [
    StringParameter::createWithAttributes(
      [
        'name' => 'message',
        'flag' => 'm',
        'default' => 'Hello World',
        'description' => 'A message to echo'
      ]
    )
  ]
);

$argh->parseArguments($argv);

echo strtoupper($argh->message) . '!' .  PHP_EOL;
```

### Example Output

```
$ php shout.php
HELLO WORLD!

$ php shout.php --message=no
NO!

$php shout.php -m 'go away'
GO AWAY!
```