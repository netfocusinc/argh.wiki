# Examples Use of Argh!

The following example PHP CLI script performs a chosen arithmetic operation on the specified operands.

```
include 'vendor/autoload.php';

use netfocusinc\argh\Argh;
use netfocusinc\argh\ArghException;
use netfocusinc\argh\CommandParameter;
use netfocusinc\argh\IntegerParameter;

try
{
  $argh = Argh::parse($argv,
    [
      CommandParameter::createWithAttribute(
        [
          'name' => 'operator',
          'options' => ['add','subtract','multiply','divide'],
          'description' => 'Mathematical operation to perform with x and y'
        ]
      ),
      IntegerParameter::createWithAttribute(
        [
          'name' => 'x_val',
          'flag' => 'x',
          'default' => 0,
          'description' => 'Variable x'
        ]
      ),
      IntegerParameter::createWithAttribute(
        [
          'name' => 'y_val',
          'flag' => 'y',
          'default' => 0,
          'description' => 'Variable y'
        ]
      )
    ]
  );

  if( !empty( $argh->operator ) )
  {
    switch($argh)
    {
      case 'add':
        echo $argh->x . '+' . $argh->y . '=' . ($argh->x + $argh->y) . PHP_EOL;
        break;

      case 'subtract':
        echo $argh->x . '-' . $argh->y . '=' . ($argh->x - $argh->y) . PHP_EOL;
        break;

      case 'multiply':
        echo $argh->x . '*' . $argh->y . '=' . ($argh->x * $argh->y) . PHP_EOL;
        break;

      case 'divide':

        if( $argh->y != 0 )
        {
          echo $argh->x . '/' . $argh->y . '=' . ($argh->x / $argh->y) . PHP_EOL;
        }
        else
        {
          echo 'Division by zero is not allowed' . PHP_EOL;
        }
    }
  }
  else
  {
    echo $argh->usage();
  }
  
}
catch(ArghException $e)
{
   echo $e->getMessage() . PHP_EOL;
}
```

### Example Output

```
$ php math.php
Usage: math.php

COMMANDS:
add
subtract
multiply
divide

OPTIONS:
-x    x_val    Variable x
-y    y_val    Variable y

$ php math.php add --x=4 --y=5
4+5=9

$ php math.php subtract -x 22 -y 13
22-13=9

$ php math.php multiply -x 9
9*0=0

$ php math.php divide -x 100
Division by zero is not allowed
```
