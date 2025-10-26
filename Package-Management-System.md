# Package Management System

The **AWT Package Management System** is responsible for discovering, loading, activating, and managing packages at runtime.  
It serves as the backbone for dynamic package execution and dependency coordination in the **AWT Framework**.

The system is composed of two key classes:  
- `PackageManager`: Handles persistent storage, activation, and metadata management of packages.  
- `Loader`: Orchestrates runtime loading, dependency handling, and circular dependency protection.

---

## PackageManager

> **Namespace:** `packages\manager`  
> **Depends on:** `DatabaseManager`, `DataManager`, `Runtime`, `EPackageStatus`, `EPackageType`

The `PackageManager` acts as the central registry for all installed packages.  
It interacts directly with the database to fetch, enable, disable, and remove packages, preparing them for runtime use by the **Loader**.

---

### Responsibilities

- Fetch package data from persistent storage.
- Initialize `Runtime` objects for each package.
- Categorize packages as **active** or **disabled**.
- Enable or disable packages in the system.
- Purge package data and associated files.

---

### Properties

```php
private DatabaseManager $databaseManager;  // Database interface for package data.
protected array $packages = [];            // All packages indexed by ID.
protected array $active = [];              // Active (enabled) packages.
protected array $disabled = [];            // Disabled (inactive) packages.
```

---

### Methods

| Method | Description |
|--------|--------------|
| `__construct()` | Initializes the internal `DatabaseManager` instance. |
| `addPackage(Package $package): void` | Adds a package object to the registry. |
| `getPackages(): array` | Returns all registered packages. |
| `getActive(): array` | Returns currently active packages. |
| `getDisabled(): array` | Returns currently disabled packages. |
| `enablePackage(int $id): void` | Enables a package by setting its database `status = 1`. |
| `disablePackage(int $id): void` | Disables a package by setting its database `status = 0`. |
| `fetchPackages(): void` | Fetches packages from the database, creates `Runtime` objects, and populates the `active` and `disabled` lists. |
| `removePackage(int $id, bool $purge = false): void` | Deletes a package from the database, optionally purging all related data via `DataManager`. |

---

### Behavior

During `fetchPackages()`, the manager:
1. Queries the `awt_package` table for registered entries.
2. Instantiates a `Runtime` object for each record.
3. Sets key attributes (author, license, version, etc.).
4. Categorizes packages based on `status` and `system_package` flags.
5. Returns a fully structured package list for runtime execution.

System packages are always loaded first, ensuring core dependencies are available before user packages.

---

## Loader

> **Namespace:** `packages\manager\loader`  
> **Extends:** `RuntimeHandler`  
> **Depends on:** `PackageManager`, `Runtime`, `RuntimeAPI`, `ERuntimeExceptions`

The `Loader` is the dynamic execution engine responsible for initializing and running all active runtime packages.  
It ensures deterministic package load order, prevents circular dependencies, and coordinates multi-package runtime execution.

---

### Responsibilities

- Retrieve active packages from the `PackageManager`.
- Extract runtime-capable objects (`RuntimeAPI` derivatives).
- Detect and prevent circular waiting chains.
- Execute package runtimes and maintain load state.

---

### Properties

```php
private PackageManager $packageManager;  // Package registry.
public array $loadingList = [];          // Pending packages to load.
public array $active = [];               // Active package references.
public array $loaded = [];               // Successfully loaded runtimes.
public array $waitListTrack = [];        // Tracks retry counts for deferred packages.
private array $waitListOrder = [];       // Tracks dependency relationships between packages.
```

---

### Constructor

```php
public function __construct()
{
    parent::__construct();
    $this->packageManager = new PackageManager();
    $this->packageManager->fetchPackages();
    $this->active = $this->packageManager->getActive();
    $this->loadingList = $this->active;
}
```

When instantiated, the `Loader` fetches all active packages from the `PackageManager` and prepares them for loading.

---

### Methods

| Method | Description |
|--------|--------------|
| `load(): void` | Iterates through all packages and executes their main runtime logic. Handles dependency order and circular waiting detection. |
| `extractPackageObject(Runtime $runtime): array` | Loads the `main.php` file of a runtime package and returns instantiated `RuntimeAPI` objects. |
| `checkForLoaded(): bool` | Checks if all required dependencies for the current package are already loaded. |
| `handleLoadOrder(Runtime $runtime): bool` | Manages package load attempts and retries up to `PACKAGE_MAX_LOAD_TRY` times. |
| `checkForCircularWaiting(): bool` | Detects circular dependencies between packages using the wait list graph. |
| `awaitListCheck(): bool` | Verifies that all runtime dependencies exist in the current loading list. |

---

### Circular Dependency Handling

The `Loader` tracks each runtime’s dependency (`waitListOrder`).  
If two packages mutually depend on each other, the `ERuntimeExceptions::CircularError` is triggered, halting the load cycle deterministically to prevent deadlocks.

---

### Integration Flow

1. `PackageManager` fetches all packages.  
2. `Loader` initializes with the active package list.  
3. Each `Runtime` is processed through `extractPackageObject()`.  
4. Dependencies are validated (`awaitListCheck()` and `checkForLoaded()`).  
5. Each package executes via `RuntimeHandler::execute()`.  
6. Loaded packages are stored for reference by dependent runtimes.

---

### Summary

The `PackageManager` and `Loader` form the **Package Management System** of AWT.  
Together, they enable:

- Deterministic runtime loading  
- Safe dependency resolution  
- Circular dependency detection  
- Runtime orchestration  

These mechanisms guarantee **non-blocking execution** and **stable dynamic loading** for all AWT runtime packages.
