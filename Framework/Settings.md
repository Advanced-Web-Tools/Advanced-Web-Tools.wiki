# Settings System

The **Settings System** in AWT provides a unified interface for managing configuration values across packages and core modules.  
It allows developers to define, store, retrieve, and initialize settings dynamically from the database while maintaining a direct link between PHP constants and database values.

---

## Overview

| Component | Responsibility |
|------------|----------------|
| `Settings` | Loads, registers, and initializes all settings from the database. |
| `SettingModel` | Represents a single setting record with metadata and helper methods. |
| `Config` | Provides static access to initialized settings via PHP constants. |

The Settings System is designed to provide both **runtime flexibility** and **compile-time convenience**, ensuring that settings can be changed at runtime while remaining easily accessible through globally defined constants.

---

## Class: Settings

> **Namespace:** `setting`  
> **Depends on:** `database\\DatabaseManager`, `setting\\model\\SettingModel`

### Purpose

The `Settings` class acts as the primary interface for managing and retrieving all AWT settings.  
It provides methods to fetch settings from the database, initialize them as global constants, and create new settings dynamically.

---

### Properties

```php
private DatabaseManager $database;  // Handles database operations.
private array $settings;            // Stores all loaded SettingModel instances.
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `fetchSettings(): self` | `Settings` | Fetches all settings from the database and loads them into memory as SettingModel instances. |
| `initSettings(): self` | `Settings` | Initializes all loaded settings as PHP constants, making them globally accessible. |
| `getSettings(): array` | `array` | Returns an array of all SettingModel instances. |
| `getSetting(string $name): ?SettingModel` | `SettingModel|null` | Retrieves a specific setting by its name. |
| `createSetting(int $package_id, string $name, string $value, int $perm, string $value_type = "text", string $category = "Miscellaneous"): int` | `int` | Creates a new setting entry in the database. Prevents duplicates by name and package. |

---

### Example

```php
use setting\\Settings;

$settings = new Settings();
$settings->fetchSettings()->initSettings();

$all = $settings->getSettings();
$siteName = $settings->getSetting('Site Name')->getValue();
```

---

## Class: SettingModel

> **Namespace:** `setting\\model`  
> **Extends:** `model\\Model`

### Purpose

Represents a single configuration entry from the `awt_setting` table.  
Each instance corresponds to a specific setting with metadata such as type, category, and permission level.

---

### Properties

```php
public int $id;                           // Unique ID of the setting.
public int $package_id;                   // Package that owns the setting.
public string $package_name;              // Human-readable package name.
public string $name;                      // Setting name.
public mixed $value;                      // Current value of the setting.
public string $value_type;                // Type of the value (text, number, etc.).
public string $category;                  // Category under which the setting is grouped.
public ?string $constName = null;         // Generated constant name for runtime reference.
public int $required_permission_level = 1; // Minimum permission level required to modify the setting.
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `setValue(mixed $value): self` | `SettingModel` | Updates the setting value in both the database and the in-memory object. |
| `createObjectConstant(): self` | `SettingModel` | Defines a PHP constant (prefixed with `SETT_`) representing the setting for global access. |
| `getValue(): mixed` | `mixed` | Returns the current value of the setting. |
| `getName(): string` | `string` | Returns the setting’s name. |
| `getObject(): self` | `SettingModel` | Returns the model instance for chaining or storage. |

---

### Example

```php
$setting = $settings->getSetting('Theme Color');
$setting->setValue('#1a1a1a');

define('SETT_UI_THEME_COLOR', $setting->getObject());
```

---

## Class: Config

> **Namespace:** `setting`  
> **Depends on:** `setting\\model\\SettingModel`

### Purpose

The `Config` class provides a static interface for accessing settings that have been defined as global constants.  
It allows developers to retrieve configuration objects directly using package and setting names.

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `getConfig(string $package_name, string $setting_name): ?SettingModel` | `SettingModel|null` | Retrieves a setting instance via its generated constant name (`SETT_PACKAGE_SETTING`). Returns null if not defined. |

---

### Example

```php
use setting\\Config;

$setting = Config::getConfig('Core', 'Theme Color');
if ($setting !== null) {
    echo $setting->getValue(); // e.g. #1a1a1a
}
```

---

## Setting Constants

Each setting is automatically converted into a constant at runtime using the following pattern:

```
SETT_<PACKAGE_NAME>_<SETTING_NAME>
```

For example:

```
SETT_AWT_THEME_COLOR
SETT_BLOG_ITEMS_PER_PAGE
```

These constants provide instant access to full `SettingModel` objects, not just their raw values.

---

## Integration with Packages

The Settings System is tightly integrated with the **Package Manager**.  
Each package can define and register its own settings, which are automatically loaded and made available through the `Settings` service.

Developers can use these settings within controllers, packages, or templates to create dynamic, configurable behaviors.

---

## Summary

The **Settings System** provides a unified, database-backed configuration layer in AWT.  
It bridges the gap between static configuration files and runtime flexibility by:

- Loading all settings from the database  
- Registering them as global constants for immediate use  
- Providing safe, type-aware update methods  
- Offering static access through the `Config` class  

This design ensures both **high performance** and **runtime configurability**.