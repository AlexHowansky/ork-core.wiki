# \Ork\Core\ConfigurableTrait

`\Ork\Core\ConfigurableTrait` provides a convention for defining and supplying configuration parameters to objects.

Classes which use this trait must define a protected array named `$config`, which contains (as keys) the names of the configuration values and optionally (as values) a default value. For example:

```php
class Foo
{

    use \Ork\Core\ConfigurableTrait;

    protected $config = [
        'foo' => null,
        'bar' => 123,
    ];

}
```

Objects which implement the trait may be configured in any of the following manners:

### Implicitly via array

```php
$config = [
    'foo' => 'thing',
    'bar' => 'some other thing',
];
$foo = new \Foo($config);
```

### Implicitly via file

```php
$foo = new \Foo('/path/to/config.json');
```

### Explicitly via element

```php
$foo = new \Foo();
$foo->setConfig('foo', 'thing');
$foo->setCOnfig('bar', 'some other thing');
```

### Explicitly via array

```php
$config = [
    'foo' => 'thing',
    'bar' => 'some other thing',
];
$foo = new \Foo();
$foo->setConfigs($config);
```

### Explicitly via file

```php
$foo = new \Foo();
$foo->loadConfig('/path/to/config.json');
```

Note all setters utilize a fluent interface, so calls can be stacked:

```php
$foo = new \Foo();
$foo
    ->setConfigs([...])
    ->loadConfig('/path/to/config.json')
    ->setConfig($name1, $value2)
    ->setConfig($name2, $value2);
```






