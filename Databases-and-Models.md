# Database and Models

The **Database and Model system** in **AWT** provides a lightweight ORM (Object Relational Mapping) layer built directly on top of PHP’s PDO.  
It is designed for easy and lightweight database access, maintaining the framework’s performance-first philosophy.

---

## Architecture Overview

AWT’s data layer is composed of two primary components:

| Component | Description |
|------------|--------------|
| `DatabaseManager` | Handles direct database communication, query building, and execution. |
| `Model` | Extends `DatabaseManager` and provides object-level access to database tables with automatic property binding. |

These two classes together provide an elegant, lightweight ORM abstraction that maintains full control over SQL structure.

---

## DatabaseManager

> **Namespace:** `database`  
> **Extends:** *None*  
> **Implements:** Core query builder and database access layer.

The `DatabaseManager` is a low-level query builder responsible for managing PDO connections and executing standard SQL operations such as  
**SELECT**, **INSERT**, **UPDATE**, and **DELETE**.

### Key Responsibilities

- Establishes and manages a **persistent PDO connection**.  
- Supports **method chaining** for building SQL queries.  
- Provides **schema inspection** (table and column existence).  
- Automatically resets query state after execution.  
- Enables **debug tracing** when `DEBUG` and `SHOW_SQL_CONNECTIONS_CALLS` are enabled.

---

### Properties

Property | Scope | Type | Description
-- | -- | -- | --
$tables | public | array | Cached table structure information, typically loaded via getTables().
$hostname | private | string | Database host name, defined by constant DB_HOSTNAME.
$username | private | string | Database username used for PDO connection (from DB_USERNAME).
$password | private | string | Database password (from DB_PASSWORD).
$database | private | string | Name of the target database (from DB_NAME).
$sql | private | string | Holds the final SQL statement being executed or built.
$selectQuery | private | string | Stores the SELECT query segment during query building.
$joinQuery | private | string | Stores the JOIN clause for the current query.
$whereQuery | private | string | Stores the WHERE clause of the current query.
$orderBy | private | array | Stores ORDER BY clause data for sorting query results.
$tableName | private | string | Defines the current table name being operated on.
$columns | private | array | List of columns used in INSERT or UPDATE statements.
$values | private | array | Values bound to parameters in prepared statements.
$joins | private | array | Stores JOIN operations queued for the query.
$conditions | private | array | WHERE conditions (parameters and their bindings).
$pdo | protected | ?PDO | PDO connection instance used for all database operations.
$lastQuery | private | string | Stores the last executed SQL query for debugging or tracing.


---

### Methods

Method | Scope | Return Type | Parameters | Description
-- | -- | -- | -- | --
__construct() | public | void | — | Initializes the PDO database connection using constants defined in awt_db.php.
__destruct() | public | void | — | Closes the PDO connection when the object is destroyed.
table(string $name) | public | self | $name — Table name | Sets the current working table for subsequent operations (used for method chaining).
insert(array $data) | public | self | $data — Associative array of column-value pairs | Prepares an INSERT query using provided key-value pairs.
executeInsert() | public | ?int | — | Executes the built INSERT query and returns the last inserted record ID, or null on failure.
select(array $columns = ['*']) | public | self | $columns — List of columns | Builds a SELECT query for specified columns.
join(string $table, string $on, string $type = 'INNER') | public | self | $table, $on, $type | Adds a JOIN clause to the current SELECT query.
where(array $conditions, bool $useNot = false, string $conjunction = 'AND') | public | self | $conditions, $useNot, $conjunction | Builds a WHERE clause with parameter binding, supporting AND/OR and negation.
like(array $conditions, bool $useNot = false) | public | self | $conditions, $useNot | Adds a LIKE or NOT LIKE clause for pattern matching.
orderBy(string $column, string $direction = 'ASC') | public | self | $column, $direction | Adds an ORDER BY clause to the current query.
get(?int $offset = null, ?int $limit = null) | public | array | $offset, $limit | Executes a SELECT query and returns the result as an associative array.
update(array $data) | public | bool | $data — Columns and values | Executes an UPDATE query with provided column-value pairs and WHERE conditions.
delete() | public | bool | — | Executes a DELETE query using the active WHERE clause.
getTables() | public | self | — | Loads a list of available tables by joining awt_table and awt_table_structure.
checkTable(string $table) | public | bool | $table — Table name | Checks whether a table exists in the database.
checkColumn(string $table, string $column) | public | bool | $table, $column | Verifies if a specific column exists within a table.
getLastQuery() | public | string | — | Returns the last executed SQL query string.
reset() | public | void | — | Resets all query builder properties and internal state.
getCallerChain() | private static | string | — | Builds a readable trace of the PHP call chain for debugging.
showDebugTrace() | private static | void | — | Displays a formatted debug trace if DEBUG mode is active.

---

### Example Usage

```php
$db = new DatabaseManager();
$result = $db->table("users")
             ->select(["id", "email"])
             ->where(["active" => 1])
             ->orderBy("id", "DESC")
             ->get();

foreach ($result as $user) {
    echo $user["email"];
}
```

---

## Model Class

> **Namespace:** `model`  
> **Extends:** `database\DatabaseManager`

The `Model` class represents the ORM layer of AWT.  
It provides **object-oriented data mapping** that allows developers to interact with database tables as PHP objects.

### Purpose

- Each `Model` class represents one database entity (table).  
- Provides CRUD operations (`selectByID`, `selectAll`, `save`, `deleteModel`, etc.).  
- Supports JSON and array serialization.  
- Integrates directly with the `DatabaseManager` for data operations.

---

### Properties

| Property | Type | Description |
|-----------|------|-------------|
| `$model_source` | `?string` | Name of the database table associated with the model. |
| `$model_id` | `?int` | ID of the current record in context. |
| `$id_column` | `?string` | Primary key column name (default `id`). |
| `$paramBlackList` | `array` | Parameters that should be excluded from save operations. |

---

### Methods

| Method | Description |
|--------|--------------|
| `selectByID(int $id, string $table = '', string $column = ''): void` | Retrieves a single record by ID and automatically populates model properties. |
| `selectAll(string $table = ''): array` | Fetches all records from a table. |
| `getParam(string $key): mixed` | Returns the value of a property dynamically. |
| `setModelId(int $id): void` | Manually sets the model’s primary key. |
| `save(): bool` | Updates the existing record in the database using the current property values. |
| `saveModel(): bool` | Inserts a new record into the database using model data. |
| `deleteModel(): bool` | Deletes the current model record from the database. |
| `paramBlackList(string $key): void` | Adds a property to the blacklist (ignored during persistence). |
| `__toString(): string` | Converts public properties to a JSON string. |
| `__toArray(): array` | Converts public properties to an associative array. |

---

### Example Usage

```php
final class User extends Model
{
    public string $username;
    public string $email;

    public function __construct()
    {
        parent::__construct();
        $this->selectById(1);
    }
}
```
OR


```php
class MediaCenterAlbum extends Model
{
    public int $id;
    public string $name;
    public array $albumContent;

    /**
     * @throws ErrorException
     */
    public function __construct(int $id)
    {
        parent::__construct();
        $this->id = $id;
        $this->selectByID($id, "media_center_album");
    }
```


---

## Summary

The **Database and Model** system in AWT delivers a fine balance between **performance**, **clarity**, and **ease of use**.  
It provides a familiar ORM interface while keeping low-level SQL control, ensuring developers maintain full transparency over query behavior.

