# Package Update System

The **Package Update System** defines how AWT packages handle data migrations, schema modifications, and cleanup operations during updates.  
It provides a standardized interface — `IPackageUpdate` — for defining safe and controlled version upgrades for any package.

---

## Overview

Every updatable AWT package can include an `update.php` file inside its root directory.  
This file is automatically detected by the **`PackageInstaller`** when a newer version of the same package is being installed.  
If a class implementing `IPackageUpdate` is found, AWT invokes it to perform update-specific operations.

---

## Interface: `IPackageUpdate`

> **Namespace:** `packages\installer\interface`

This interface defines the structure required to perform package update procedures.

### Definition

```php
namespace packages\installer\interface;

interface IPackageUpdate
{
    public function update(int $packageId, string $packageName): bool;
}
```

### Method

| Method | Description |
|--------|--------------|
| `update(int $packageId, string $packageName): bool` | Called automatically when a package is updated. Used to modify database structures, migrate data, or adjust configuration. Returns `true` if update succeeds, otherwise `false`. |

---

## Update Lifecycle

When a package update is triggered, AWT performs the following sequence:

1. **Version check** — Compares the installed version with the one defined in the manifest.  
2. **Backup** — Existing data and structures are optionally backed up for rollback safety.  
3. **Update detection** — The system searches for an `update.php` file in the package root.  
4. **Interface validation** — If a class implements `IPackageUpdate`, it is instantiated.  
5. **Execution** — The `update()` method is called with the package ID and name.  
6. **Finalization** — Upon success, the new version is registered and old references are cleared.

---

## Example Implementation

Below is an example implementation of an update handler that creates or modifies a table used by the **AWT Store** system.

```php
use database\creator\ColumnCreator;
use database\creator\TableWizard;
use packages\installer\interface\IPackageUpdate;

final class AWTStoreUpdate implements IPackageUpdate
{
    private TableWizard $dbWizard;
    private ColumnCreator $columnCreator;

    public function update(int $packageId, string $packageName): bool
    {
        /*
         * Stores installed packages from online store
         */

        $this->dbWizard = new TableWizard($packageId);

        $id = ColumnCreator::INT("id", 255)->autoIncrement()->primary();
        $uid = ColumnCreator::VARCHAR("store_uid", 255)->unique();

        $this->dbWizard
            ->addColumn($id)
            ->addColumn($uid)
            ->createTable("store_packages");

        return true;
    }
}
```

---

## Example Package Structure

```
└── AWTStore/
    ├── update.php
    ├── manifest.json
    ├── main.php
    └── data/
        └── ...
```

- **update.php** — Contains the class implementing `IPackageUpdate`.  
- **manifest.json** — Defines the new version and compatibility range.  
- **main.php** — Runtime entry point for the package.

---

## Key Benefits

- **Automatic upgrade detection** — AWT automatically runs the update script when a newer version is installed.  
- **Data-safe operations** — Enables schema migrations or data patches without manual SQL.  
- **Flexible design** — Developers can add or alter tables, seed new data, or perform cleanup tasks.  

---

## Summary

The **AWT Package Update System** ensures consistent and controlled package versioning.  
By implementing `IPackageUpdate`, developers can automate database migrations, introduce new features, and maintain backward compatibility — all within the AWT runtime lifecycle.
