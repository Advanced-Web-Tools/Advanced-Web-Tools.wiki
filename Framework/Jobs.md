# AWT Jobs System

The **AWT Jobs System** defines a set of automatically executed scripts located within:

```
/awt_src/jobs/
```

These jobs are initialized at **framework startup**, before any runtime packages or user-defined modules are loaded.  
They handle early initialization tasks such as **loading global settings**, **building domain constants**, and **activating the autoloader**.

---

## Overview

| File | Location | Purpose |
|------|-----------|----------|
| `awt_settings.php` | `/awt_src/jobs/` | Loads system settings from the database and initializes constants. |
| `awt_domainBuilder.php` | `/awt_src/jobs/` | Generates the global `HOSTNAME` constant using the configured domain. |
| `awt_autoLoader.php` | `/awt_src/jobs/loaders/` | Registers and initializes the AWT autoloader to handle dynamic class loading. |

All files in this directory are executed **automatically during AWT boot** and play a critical role in preparing the runtime environment.

---

## 1. File: `awt_settings.php`

### Purpose
Initializes all AWT configuration settings from the database and defines global constants for system-wide use.  
Ensures that essential configuration values (such as the website name) are available before any other components load.

### Implementation

```php
use setting\Settings;
use setting\Config;

$settings = new Settings();

$settings->fetchSettings()->initSettings();

if (defined("SETT_AWT_WEBSITE_NAME")) {
    $val = Config::getConfig("AWT", "website name")->getValue();
    define("WEB_NAME", $val);
} else {
    define("WEB_NAME", "AWT");
}
```

### Description

| Step | Description |
|------|--------------|
| 1 | Creates a new instance of the `Settings` class. |
| 2 | Fetches all records from the `awt_setting` database table and initializes them as PHP constants. |
| 3 | Checks whether the `SETT_AWT_WEBSITE_NAME` constant is defined. |
| 4 | If defined, retrieves its value through `Config::getConfig()` and defines the global constant `WEB_NAME`. |
| 5 | If not found, defaults the site name to `AWT`. |

### Scope
- **Execution phase:** Early system boot (pre-package load)  
- **Location:** `/awt_src/jobs/awt_settings.php`

---

## 2. File: `awt_domainBuilder.php`

### Purpose
Generates the global constant `HOSTNAME` by retrieving the current domain and configured hostname path using the function `getDomainName()`.

### Implementation

```php
require_once FUNCTIONS . "awt_getDomain.fun.php";
define("HOSTNAME", getDomainName());
```

### Description

| Step | Description |
|------|--------------|
| 1 | Includes the global domain function `awt_getDomain.fun.php` from the functions directory. |
| 2 | Calls `getDomainName()` to construct the full base URL. |
| 3 | Defines the constant `HOSTNAME`, which represents the framework’s root domain. |

### Example

```php
echo HOSTNAME; 
// Example Output: https://example.com/
```

### Scope
- **Execution phase:** System boot sequence  
- **Location:** `/awt_src/jobs/awt_domainBuilder.php`

---

## 3. File: `awt_autoLoader.php`

### Purpose
Activates the **AWT Autoloader** during the framework’s startup process.  
This ensures that all subsequent class references are automatically resolved from the `/awt_src/classes/` and `/awt_src/packages/` directories.

### Implementation

```php
include_once FUNCTIONS . 'awt_autoLoader.fun.php';

spl_autoload_register();
```

### Description

| Step | Description |
|------|--------------|
| 1 | Includes the autoloader function file (`awt_autoLoader.fun.php`). |
| 2 | Registers the autoloading mechanism globally using `spl_autoload_register()`. |
| 3 | Ensures that any referenced class within AWT or its packages is automatically included and initialized. |

### Scope
- **Execution phase:** Initial bootstrap  
- **Location:** `/awt_src/jobs/loaders/awt_autoLoader.php`

---

## Execution Order

During the AWT startup sequence, all job scripts are executed in the following order:

1. **Autoloader Initialization** (`loaders/awt_autoLoader.php`)  
   Ensures that all class references can be dynamically resolved.

2. **Settings Initialization** (`awt_settings.php`)  
   Loads system and package-level settings from the database.

3. **Domain Builder** (`awt_domainBuilder.php`)  
   Defines the base domain and hostname constants for global reference.

---

## Summary

| Job File | Execution Phase | Purpose |
|-----------|-----------------|----------|
| `loaders/awt_autoLoader.php` | Startup | Registers the global AWT autoloader. |
| `awt_settings.php` | Startup | Loads settings and defines global constants such as `WEB_NAME`. |
| `awt_domainBuilder.php` | Startup | Constructs the global `HOSTNAME` constant using current domain info. |

The **AWT Jobs System** is an essential part of the initialization pipeline, preparing the framework environment before packages or runtime modules are loaded.  
These scripts ensure that all global dependencies-autoloading, settings, and domains-are configured and ready for execution.
