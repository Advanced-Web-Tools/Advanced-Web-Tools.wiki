# Table Wizard

The **Table Wizard** is a database creation and schema management utility in AWT.  
It provides a programmatic interface for defining and generating tables and columns directly from PHP classes, ensuring structural consistency between runtime definitions and the database.

---

## Overview

The Table Wizard allows packages or system modules to dynamically create or modify database tables.  
It integrates with the AWT internal schema tracking system (`awt_table` and `awt_table_structure`) to keep an updated record of all database entities created by the framework or packages.

---

## Class: `TableWizard`

> **Namespace:** `database\creator`  
> **Extends:** `database\DatabaseManager`  
> **Depends on:** `ColumnCreator`

### Purpose

`TableWizard` simplifies the creation and modification of database tables by abstracting SQL generation into structured method calls.  
It also automatically registers created tables and columns into AWT’s internal table registry.

---

## Properties

| Property | Scope | Type | Description |
|-----------|--------|------|-------------|
| `$columns` | **private** | `array` | List of column definitions to include in the table being created. |
| `$creatorID` | **private** | `int` | ID of the package or component responsible for table creation (used for registry tracking). |

---

## Constructor

```php
public function __construct(int $packageId)
```

Initializes the `TableWizard` with a reference to the package ID that owns the database entity.  
Calls the parent constructor (`DatabaseManager`) to establish a database connection.

| Parameter | Type | Description |
|------------|------|-------------|
| `$packageId` | `int` | Unique identifier of the package using the wizard. |

---

## Methods

| Method | Description |
|--------|--------------|
| `addColumn(ColumnCreator $column): self` | Adds a column definition to the internal column list for later use in table creation. |
| `addColumnToTable(string $tableName, ColumnCreator $column): bool` | Adds a new column to an existing table if it does not already exist. Updates both the SQL table and AWT’s schema tracking table. |
| `createTable(string $tableName): bool` | Creates a new table using all previously added column definitions. Automatically inserts metadata into `awt_table` and `awt_table_structure`. |

---

### Example - Creating a Table

```php
use database\creator\TableWizard;
use database\creator\ColumnCreator;

// Initialize wizard for package with ID 5
$wizard = new TableWizard(5);

// Define table columns
$id = ColumnCreator::INT('id', '11')->autoIncrement()->primary();
$title = ColumnCreator::VARCHAR('title', '255')->nullable();
$content = ColumnCreator::LONGTEXT('content');
$created = ColumnCreator::TIMESTAMP('created_on')->default('CURRENT_TIMESTAMP', true);

// Add columns to wizard
$wizard->addColumn($id)
       ->addColumn($title)
       ->addColumn($content)
       ->addColumn($created);

// Create table
$wizard->createTable('articles');
```

This code will generate a table named **articles**, insert its definition into the internal AWT table registry, and create the following schema:

```sql
CREATE TABLE `articles` (
    `id` INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `title` VARCHAR(255) NULL,
    `content` LONGTEXT NOT NULL,
    `created_on` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
```

---

## Class: `ColumnCreator`

> **Namespace:** `database\creator`  
> **Used by:** `TableWizard`

### Purpose

`ColumnCreator` defines the structure of an individual database column.  
It supports data types, constraints, indexes, default values, and foreign key relations - all encapsulated as reusable PHP objects.

---

## Properties

| Property | Scope | Type | Description |
|-----------|--------|------|-------------|
| `$type` | **public** | `string` | SQL data type (e.g. `INT`, `VARCHAR`, `TEXT`). |
| `$name` | **public** | `string` | Column name. |
| `$default` | **public** | `string` | Default value assigned to the column. |
| `$autoIncrement` | **public** | `bool` | Indicates whether the column is auto-incremented. |
| `$length` | **public** | `string` | Length or size specification (e.g. 255 for VARCHAR). |
| `$nullable` | **public** | `bool` | Determines if the column allows `NULL` values. |
| `$index` | **public** | `string` | Index type: `PRIMARY`, `UNIQUE`, or `INDEX`. |
| `$foreignKeyReferenceTable` | **public** | `?string` | Target table for a foreign key. |
| `$foreignKeyReferenceColumn` | **public** | `?string` | Target column for a foreign key. |
| `$onDelete` | **public** | `?string` | Action to apply on delete (e.g. `CASCADE`). |
| `$onUpdate` | **public** | `?string` | Action to apply on update (e.g. `SET NULL`). |
| `$defaultAsDefined` | **private** | `bool` | Whether the default value should be used as a literal SQL expression. |

---

## Static Factory Methods

| Method | Description |
|--------|--------------|
| `INT(string $name, string $length): self` | Creates a numeric column definition. |
| `VARCHAR(string $name, string $length): self` | Creates a string column with specified length. |
| `TEXT(string $name): self` | Creates a `TEXT` column. |
| `LONGTEXT(string $name): self` | Creates a `LONGTEXT` column. |
| `DATE(string $name): self` | Creates a `DATE` column. |
| `TIMESTAMP(string $name): self` | Creates a `TIMESTAMP` column. |

---

## Instance Methods

| Method | Description |
|--------|--------------|
| `default(string $value, bool $asDefined = false): self` | Sets a default value for the column. |
| `autoIncrement(): self` | Marks the column as `AUTO_INCREMENT`. |
| `nullable(): self` | Allows `NULL` values in the column. |
| `primary(): self` | Marks the column as the primary key. |
| `unique(): self` | Adds a unique constraint. |
| `index(): self` | Creates a standard non-unique index. |
| `foreignKey(string $referenceTable, string $referenceColumn, ?string $onDelete = null, ?string $onUpdate = null): self` | Adds a foreign key reference with optional ON DELETE/ON UPDATE rules. |
| `generateColumnSQL(): string` | Generates the SQL string representing the column definition. |
| `generateForeignKeySQL(): ?string` | Generates the SQL clause for foreign key constraints if defined. |

---

## Example - Adding a Column

```php
$wizard = new TableWizard(2);
$column = ColumnCreator::VARCHAR('email', '255')->unique()->nullable();

$wizard->addColumnToTable('users', $column);
```

This will add a column `email` to the `users` table if it doesn’t exist and register the change in the AWT internal table structure.

---

## Summary

The **Table Wizard** and **Column Creator** work together as a high-level database definition API.  
They simplify schema generation, enforce structural consistency, and automatically record all created entities in the framework’s internal database registry.
