# Collectible/Mutable Objects
Many objects in the PHPunk framework can be used with common array-like or simple object-like syntax. For example, database result objects can be used as the basis of a `foreach` loop, just like an array. PHPunk provides two PHP traits to allow simplified syntax when working with framework objects.

## Collectible Trait
The `collectible` trait supports array-like syntax, as well as the base implementation for storing and accessing internal data. It implements the following interfaces to support common language constructs for arrays. For convenience, these interfaces are all bundled into a single interface called `collection`.
* `ArrayAccess` enables array bracket syntax:
    * `$var = $obj['key'];`
    * `$obj['key'] = $var;`
    * `$boolvar = isset($obj['key']);`
    * `unset($obj['key']);`
* `Countable` enables support for the `count()` function: `$size = count($obj);`
* `Iterator` enables support for `foreach` loops: `foreach ($obj as $key => $value)`

## Mutable Trait
The `mutable` trait inherits from the `collectible` trait and supports simple object-like syntax.
* Getters/Setters:
    * `$var = $obj->key;`
    * `$obj->key = $var;`
    * `$boolvar = isset($obj->key);`
    * `unset($obj->key);`
* Map-like Methods:
    * `$var = $obj->get('key');`
    * `$obj->put('key', $var);`
    * `$boolvar = $obj->has('key');`
    * `$obj->remove('key');`

The `get()` method also supports an optional second argument to provide a default value if the specified key does not exist. For example, in the following example:

`$name = $obj->get('name', 'n/a');`

The `$name` variable will contain the string 'n/a' if the object doesn't contain a value for the key 'name'. The same behavior can also be accessed by using the key as the method name and the default value as the only argument. The previous example could be rewritten like so:

`$name = $obj->name('n/a');`

## Object Class
The dubiously-named `object` class is a general-purpose class that uses the `mutable` and `collectible` traits. It adds a constructor that can receive the data to be stored in the object in multiple forms:
* as an array (indexed or associative)
* as a vanilla object (field names become keys)
* as an object that uses the `collectible` trait
* as an object that implements the `Iterator` interface

The `object` class also implements the `JsonSerializable` interface so that instances can be passed as-is into the `json_serialize()` function and only output the key-value pairs that have been populated on the object:

`$json = json_serialize($obj);`

While the inverse call to `json_deserialize()` will not result in an instance of `object`, the return value can easily be used as the argument to `object`'s constructor:

`$obj = new object(json_deserialize($json));`
