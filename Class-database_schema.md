# class database_schema

## Constructors

### `__construct($mysql)`

**Parameters**
* `$mysql` _mysqli_ A previously-established MySQL connection.

## Properties

### `insert_id`
_integer_ The last auto-generated ID from MySQL.

### `<table name>`
_database_table_ Alias of `get_table(<table name>)`

## Public Methods

### `query($sql, $params = array())` or `query($sql, $param1, $param2, ...)`
Executes a SELECT query.

**Parameters**
* `$sql` _string_ A standard SQL query string.
* `$params` _array_ Array of query parameters. These may also be passed as a variable argument list.

**Returns**
* Instance of `database_result` on success, or `FALSE` on failure.

### `execute($sql, $params = array())` or `execute($sql, $param1, $param2, ...)`
Executes an INSERT, UPDATE, or DELETE query.

**Parameters**
* `$sql` _string_ A standard SQL query string.
* `$params` _array_ Array of query parameters. These may also be passed as a variable argument list.

**Returns**
* `TRUE` on success, or `FALSE` on failure.

### `table_exists($name)`
Returns whether a table with the given name has been defined in the database schema.

**Parameters**
* `$name` _string_ The name of the database table.

**Returns**
* `TRUE` if the table name is defined, or `FALSE` otherwise.

### `get_table($name)`
Returns the `database_table` object with the given name.

**Parameters**
* `$name` _string_ The name of the database table.

**Returns**
* A `database_table` object if the table name is defined, or `FALSE` otherwise.