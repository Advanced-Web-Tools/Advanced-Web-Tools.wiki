# Package Installation System

The **Package Installation System** defines how AWT packages initialize their databases, configuration, or runtime resources during installation.  
It provides a standardized mechanism to automate post-installation tasks through the `IPackageInstall` interface.

---

## Overview

Every installable AWT package can include an `install.php` file that executes automatically when the package is installed.  
This file must define a class implementing the **`IPackageInstall`** interface, which AWT’s package manager detects and invokes after unpacking and manifest validation.

---

## Interface: `IPackageInstall`

> **Namespace:** `packages\installer\interface`

This interface defines the contract that all installation handlers must follow.

### Definition

```php
namespace packages\installer\interface;

interface IPackageInstall
{
    public function postInstall(int $packageID, string $packageName): bool;
}
```

### Method

| Method | Description |
|--------|--------------|
| `postInstall(int $packageID, string $packageName): bool` | Called automatically after a package is installed. Used to create database tables, register runtime events, or perform setup logic. Returns `true` if installation succeeds, otherwise `false`. |

---

## Installation Lifecycle

When a package is installed, AWT performs the following steps:

1. **Manifest validation** - Ensures all required metadata fields are valid.  
2. **Extraction** - The package files are unpacked into the runtime environment.  
3. **Installer detection** - The system looks for an `install.php` file in the package root.  
4. **Interface check** - If a class implementing `IPackageInstall` is found, AWT instantiates it.  
5. **Execution** - The `postInstall()` method is executed with the package ID and name.  
6. **Result handling** - If `postInstall()` returns `true`, installation is finalized; otherwise, it is rolled back.

---

## Example Implementation

Below is an example of a simple package installer that creates database tables using the `TableWizard` and `ColumnCreator` classes.

```php
use database\creator\ColumnCreator;
use database\creator\TableWizard;
use packages\installer\interface\IPackageInstall;

class QuilInstall implements IPackageInstall
{
    public function postInstall(int $packageID, string $packageName): bool
    {
        $wizard = new TableWizard($packageID);

        $id = ColumnCreator::INT('id', '255')->autoIncrement()->primary();
        $title = ColumnCreator::VARCHAR('title', '255');
        $content = ColumnCreator::LONGTEXT('content')->nullable();

        $wizard->addColumn($id);
        $wizard->addColumn($title);
        $wizard->addColumn($content);

        return $wizard->createTable('quil_example_table');
    }
}
```

This example demonstrates:

- How a package installer can **define database structure** programmatically.  
- That it returns a boolean to indicate **success or failure**.  
- That AWT automatically provides the **package ID** and **package name** parameters.

---

## Example Package Structure

```
└── Quil/
    ├── install.php
    ├── manifest.json
    ├── main.php
    └── data/
        └── ...
```

- **install.php** - Contains the class implementing `IPackageInstall`.  
- **manifest.json** - Metadata and dependency definitions.  
- **main.php** - Entry point executed after successful installation.

---

## Key Benefits

- **Automation** - No manual SQL migrations required.  
- **Consistency** - All installers follow the same API contract.  
- **Safety** - AWT automatically aborts or rolls back failed installations.  
- **Extensibility** - Any logic can be added to `postInstall()` (database setup, file creation, data seeding, etc.).  

---

## Summary

The **AWT Package Installation System** ensures that every installable package can initialize its own environment cleanly and consistently.  
By implementing the `IPackageInstall` interface, developers can create self-contained, automated setup procedures that integrate seamlessly with the framework’s package lifecycle.
