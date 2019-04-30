# List Parameters

ListParameters can hold an array of values. These parameters are useful for CLI scripts that need a list of inputs (for example a list of ID numbers).

On the command line, ListParameters are set using bracket syntax (e.g. `--list=[1,2,3]`)

## Example Using List Parameter

```
$argh = new Argh(
  [
    ListParameter::createWithAttributes(
      [
        'name' => 'ids',
        'flag' => 'n',
        'description' => 'A list of document IDs to delete'
      ]
    )
  ]
);

$argh->parseArguments($argv);

foreach($argh->ids as $id)
{
  // Delete the document with $id
  echo 'Deleted document #' . $id . PHP_EOL;
}
```

### Example Output

```
$ php delete-documents.php --ids=[9,63,81]
Deleted document #9
Deleted document #63
Deleted document #81
```