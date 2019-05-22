# Database Schema
Most database-related actions are handled through the `\PHPunk\Database\schema` class. The public methods on this class fall into four categories.

## Tables
There are five methods dealing with tables:
* `table_exists($name)` returns whether or not a table is defined.
* `get_table($name)` returns a table definition.
* `add_table($name[, $pkey = 'id'])` defines a table or bridge table.
  * The optional `$pkey` argument gives the name of the primary key field.
* `remove_table($name)` removes a table definition.
* `clear_tables()` removes all table definitions.

## Relationships
There are five methods dealing with table relationships:
* `relation_exists($name)` returns whether or not a relationship is defined.
* `get_relation($name)` returns a relationship definition.
* `add_relation($rel_name, $ptable_name, $ftable_name, $fkey)` defines a foreign key relationship.
  * The `$ptable_name` parameter gives the name of the primary table.
  * The `$ftable_name` parameter gives the name of the foreign table.
  * The `$fkey` parameter gives the name of the foreign key field on the foreign table.
* `remove_relation($name)` removes a relationship definition.
* `clear_relations()` removes all relationship definitions.

## Records
There are three methods dealing with individual records:
* `get_record($table_name, $record_id[, $rel_name = false])` returns a record from the named table, based on its primary key.
  * The optional `$rel_name` argument specifies a related table to query, based on the original table's primary key.
* `put_record($table_name, $record)` creates or updates the given record on the named table.
* `remove_record($table_name, $record_id)` deletes the record from the named table, based on its primary key.

## Queries
There are two methods for running raw database queries. Both methods can be called with an array of query parameters or a variable argument list.
* `query($sql[, $params = array()])` runs a query that returns a result.
  * Alternatively: `query($sql[, $param1[, $param2[, ...]]])`
* `execute($sql, $params = array())` runs a query that doesn't return a result.
  * Alternatively: `execute($sql[, $param1[, $param2[, ...]]])`

# Table Structures and Relationships

## Tables

## Relationships

## Bridge Tables

# Queries and Results

## Queries

## Results
The `\PHPunk\Database\result` class implements a number of PHP interfaces.
* `Iterator` allows the object to be used as the basis for a `foreach` loop.
  * ex: `foreach ($result as $record) { /* do something with the record */ }`
* `Countable` allows the object to passed to `count()` to find the number of record returned.
  * ex: `$num_records = count($result);`
* `ArrayAccess` allows each record in the result to be accessed as an array index.
  * ex: `$record = $result[7];`
* `JsonSerializable` allows the result to be serialized as a JSON object.
  * ex: `echo json_encode($result);`

In addition, the following public properties are available:
* `found` returns the number of records in the database that match the query that return the current result, regardless of any LIMIT or OFFSET clauses.
* `first` returns the first record in the result, or `NULL` if the result is empty.

## Records
The `\PHPunk\Database\record` class implements these PHP interfaces:
* `ArrayAccess` allows each field in the record to be accessed as an array index.
  * ex: `$name = $record['name'];` _or_ `$name = $record->name;`
* `JsonSerializable` allows the result to be serialized as a JSON object.
  * ex: `echo json_encode($record);`

In addition, the `toArray()` method can be called to return an associative array containing the raw field values.