
Framework CMS Core Documentation v1.0
=======================================

## Database.php

Notes:
- Please see note A regarding the `$conditions` parameter at the end of document


1. Get single row from databse

    ```php

    Database::getRow('tbl_name', array $conditions) : array

    // Example:
    $row = $app->db->getRow($tbl_name, ['id' => ...]);

    // return:
    [
        'id'        => 1,
        'column_1'  => ...,
        'column_2'  => ...
    ]

    // note: if row not exists, returns empty array: []
    //       check with empty($data)   // ---> row was not found

    // throws:
    // if table or column does not exists
    ```

2. Read range of rows from database

    ```php

    Database::readAll('tbl_name', array $conditions, int $limit = INF) : array

    // Example:
    $rows = $app->db_logs->readAll($tbl_name, ['column_1' => ..., 'column_2' => ...]);

    // return:
    [
        [
            'id'        => 1,
            'column_1'  => ...,
            'column_2'  => ...
        ],
        [
            'id'        => 2,
            'column_1'  => ...,
            'column_2'  => ...
        ],
    ]

    // note: if row not exists, returns empty array: []
    //       check with empty($data)   // ---> no rows found

    // throws:
    // if table or column does not exists
    ```

3. Update existing row(s) with new data

    ```php

    Database::write('tbl_name', array $conditions, array $data) : int

    // Example:
    $count = $app->db_admin->write($tbl_name, ['id' => ...], ['column_1' => ...]);

    // return:
    // number of rows affected

    // note:
    // if previous data is equal to new data, returns 0
    // (no column values changes)

    // throws:
    // if table or column does not exists
    ```

4. Create new row in the database

    ```php

    Database::addRow('tbl_name', array $data) : int

    // Example:
    $id = $app->db->addRow($tbl_name, ['column_1' => ..., 'column_2' => ...]);

    // return:
    // the last autoincrement id

    // throws:
    // if data type mismatch, or constraints met
    ```

5. Get count of rows from database

    ```php

    Database::count('tbl_name', array $conditions) : int

    // Example:
    $count = $app->db->count($tbl_name, ['column_1' => ..., 'column_2' => ...]);

    // return:
    // the number of rows that were matched

    // throws:
    // if table or column does not exists
    ```

6. Check if row exists in database

    ```php

    Database::exists('tbl_name', array $conditions) : bool

    // Example:
    $count = $app->db->exists($tbl_name, ['column_1' => ..., 'column_2' => ...]);

    // return:
    // true  if at least a row with the specified conditions exist in the table,
    // false otherwise

    // throws:
    // if table or column does not exists
    ```

7. Perform query and return the matched rows from database

    ```php
    Database::query('tbl_name', string $query, array $values) : array

    // Example 1:
    $rows = $app->db->query($tbl_name, "SELECT * FROM `{$tbl_name}` WHERE `column_1` = ? AND `column_2` = ?", [$col_1, $col_2]);

    // Example 2:
    $sql    = "SELECT * FROM `{$tbl_name}` WHERE `column_1` = ? AND `column_2` = ?";
    $params = [$col_1, $col_2];
    $rows   = $app->db->query($tbl_name, $sql, $params);

    // Example 3:
    $query = ['column_1' => $col_1, 'column_2' => 'col_2'];

    $where  = implode(' AND ', array_keys(array_map(fn($key) => "`$key` = ?", $query));     // "`column_1` = ? AND `column_2` = ?"
    $params = array_values($query);                                                         // $col_1, 'col_2'

    $sql    = "SELECT * FROM `{$tbl_name}` WHERE $where";
    $rows   = $app->db->query($tbl_name, $sql, $params);

    // return:
    [
        [
            'id'        => 1,
            'column_1'  => ...,
            'column_2'  => ...
        ],
        [
            'id'        => 2,
            'column_1'  => ...,
            'column_2'  => ...
        ],
    ]

    // note: if row not exists, returns empty array: []
    //       check with empty($data)   // ---> no rows found

    // throws:
    // if table or column does not exists
    ```

8. Execute statement in database (no rows fetched from database)

    ```php
    Database::execute('tbl_name', string $query) : bool

    // Example 1:
    $result = $app->db->execute($tbl_name, "DELETE `{$tbl_name}` WHERE `column_1` = ? AND `column_2` = ?", [$col_1, $col_2]);

    // Example 2:
    $result = $app->db->execute($tbl_name, "SET NAMES utf8");

    // return:
    // true if no errors, false if an error occurred (but not an exception)

    // throws:
    // on bad query, throws database exception
    ```

### Note A - Advanced conditions usage

Consider the following code:

```php
$conditions = ['a' => ..., 'b' => ...]
```

In this case, it translates to this SQL query:
```SQL
SELECT * FROM table WHERE `a` = ... AND `b` = ...
```


1. Operators can be specified like this:

```php
$conditions = ['a[<>]' => ..., 'b[>]' => ...]
```

In this case, it translates to this SQL query:
```SQL
SELECT * FROM table WHERE `a` <> ... AND `b` > ...
```


2. An array for the values can be specified like this:

```php
$conditions = ['a' => [1, 2, 3], 'b' => ['hammed', 'kourosh', 'david']];
```

In this case, it translates to this SQL query:
```SQL
SELECT * FROM table WHERE `a` IN (1, 2, 3) AND `b` IN ('hammed', 'kourosh', 'david')
```
