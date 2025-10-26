# Packages

Also referred to as **Runtime**, packages represent the **core principle of modularity in AWT**.  
Each package operates as an isolated runtime unit with its own controlled life cycle and deterministic behavior.

---

## Package Structure

Every AWT package consists of the following files:

| File | Description |
|------|--------------|
| `manifest.json` | Metadata describing the package, versioning, and compatibility. |
| `main.php` | Entry point for runtime execution. |
| `install.php` | *(Optional)* Post-installation script — used for operations such as database migrations or setup. |
| `update.php` | *(Optional)* Post-update script — used for cleanup, migrations, or reconfiguration. |


By following this principle your package structure should look like this.

> **Note**: If your package has an icon defined in `manifest.json`. It needs to be placed under `data/icon/<name>`

```
└── AWTStore/
    ├── install.php
    ├── main.php
    ├── manifest.json
    ├── update.php
    └── data/
        └── icon/
            └── store.png
```
---

## Manifest

The `manifest.json` file provides essential metadata during the installation process.
All values are stored in `awt_package` table, and are updated when package is updated.  
It defines package name, version, type, and compatibility with specific AWT versions.

### Example

```json
{
  "theme": {
    "storeId": null,
    "name": "AWTTheme",
    "description": "Theme for Advanced Web Tools website",
    "icon": "",
    "previewImage": "",
    "version": "1.0.0",
    "minimumAwtVersion": "24.10.1",
    "maximumAwtVersion": "",
    "packageType": "2",
    "license": "",
    "licenseUrl": "",
    "author": "ElStefanos",
    "system": false
  }
}
```

Types that are required in `manifest.json`, are:

- name
- version
- minimumAwtVersion
- packageType (1/2 Refer to `EPackageType`)

<br>


> During installation, AWT validates the manifest file and initializes the corresponding `Package` class instance through the `ManifestReader`.

---

## Package Class

> **Class:** `Package`  
> **Namespace:** `packages`  
> **Depends on:** `EPackageStatus`, `EPackageType`

### Properties

```php
protected ?int $id = null;                      // Unique identifier for the package.
protected ?string $storeId = null;              // Store reference (currently unused).
protected ?int $installedBy = null;             // ID of the administrator who installed the package.
public string $name;                            // Package name.
public ?string $description = null;             // Package description.
public ?string $icon = null;                    // Path to the package icon.
public ?string $previewImage = null;            // Path to preview image.
protected ?string $version = null;              // Package version.
protected string $minimumAwtVersion;            // Minimum required AWT version.
protected ?string $maximumAwtVersion = null;    // Maximum supported AWT version.
public EPackageType $packageType;               // Package type (System, Plugin, Theme).
protected ?string $installationDate = null;     // Installation date.
public ?string $license = null;                 // License type.
public ?string $licenseUrl = null;              // License details URL.
public ?string $author = null;                  // Author name.
public ?string $packagePath = null;             // Package filesystem path.
public bool $systemPackage = false;             // Whether it is a core system package.
public EPackageStatus $packageStatus = EPackageStatus::Disabled; // Current activation state.
```

All properties are initialized through the **ManifestReader**.

---

### Methods

| Method | Description |
|--------|--------------|
| `getId(): ?int` | Returns the package ID. |
| `setId(?int $id): void` | Sets the package ID. |
| `getStoreId(): ?int` | Returns the store ID (obsolete). |
| `setStoreId(?string $storeId): void` | Sets the store ID (obsolete). |
| `getInstalledBy(): ?int` | Returns the ID of the administrator who installed the package. |
| `setInstalledBy(?int $installedBy): void` | Sets the installer ID. |
| `getIcon(): ?string` | Returns the icon path. |
| `setIcon(?string $icon): void` | Sets the icon path. |
| `getPreviewImage(): ?string` | Returns the preview image path. |
| `setPreviewImage(?string $previewImage): void` | Sets the preview image path. |
| `getVersion(): ?string` | Returns the version. |
| `setVersion(?string $version): void` | Sets the version. |
| `getMinimumAwtVersion(): ?string` | Returns the minimum AWT version. |
| `setMinimumAwtVersion(?string $minimumAwtVersion): void` | Sets the minimum supported AWT version. |
| `getMaximumAwtVersion(): ?string` | Returns the maximum AWT version. |
| `setMaximumAwtVersion(?string $maximumAwtVersion): void` | Sets the maximum supported version. |
| `setPackageType(?EPackageType $packageType): void` | Sets the package type (Plugin/Theme/System). |
| `getPackageType(): ?EPackageType` | Returns the package type. |
| `getInstallationDate(): ?string` | Returns the installation date. |
| `setInstallationDate(?string $installationDate): void` | Sets the installation date. |
| `getInfo(): array` | Returns an associative array with all package properties. |

---

## Enumerations

### `EPackageType`

```php
enum EPackageType {
    case System;
    case Plugin;
    case Theme;
}
```

### `EPackageStatus`

```php
enum EPackageStatus {
    case Active;
    case Disabled;
}
```

---

## Manifest Reader

> **Class:** `ManifestReader`  
> **Extends:** `Package`  
> **Depends on:** `EPackageType`

This class reads and constructs package instances from `manifest.json` definitions.

### Properties

```php
public array $manifest;
private string $path;
```

### Methods

| Method | Description |
|--------|--------------|
| `__construct(string $path)` | Accepts the filesystem path of the package. |
| `readManifest(): self` | Reads and parses the manifest file (returns `self` for chaining). |
| `getManifest(): array` | Returns the parsed manifest data. |
| `createPackage(): ?Package` | Instantiates and returns a new `Package` object based on manifest data. |

---

### Summary

Packages are the **core runtime abstraction** of AWT.  
They provide true **modularity, runtime extensibility, and deterministic behavior**, allowing developers to add or replace system functionality without affecting the core kernel or requiring a restart.  
Each package behaves as a **self-contained runtime**, connected through the event system and governed by the AWT micro-kernel.
