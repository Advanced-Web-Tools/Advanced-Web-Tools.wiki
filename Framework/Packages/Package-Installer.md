# Package Installer

The **Package Installer** handles the installation, update, file extraction, and registration of AWT packages.  
It processes uploaded `.zip` archives, reads their manifests, and installs or updates them inside the AWT system.

---

## Responsibilities

| Task | Description |
|------|--------------|
| Upload | Handles temporary upload of package files via `DataManager`. |
| Extraction | Unpacks the ZIP archive to a temporary directory. |
| Manifest Reading | Reads metadata and initializes the `Package` object using `ManifestReader`. |
| Installation | Inserts or updates package data in `awt_package` table. |
| Script Execution | Executes `install.php` or `update.php` if found. |
| File Transfer | Moves package files to `/packages/<name>/`. |
| Data Import | Imports bundled icons, images, and media files. |
| Cleanup | Deletes temporary files and uploaded data. |

---

## Class Information

> **Class:** `PackageInstaller`  
> **Namespace:** `packages\\installer`  
> **Depends on:** `DatabaseManager`, `DataManager`, `ManifestReader`, `PackageManager`, `ObjectHandler`, `IPackageInstall`, `IPackageUpdate`, `EPackageType`, `EDataType`, `EDataOwnerType`

---

## Properties

```php
public Package $package;
public Admin $admin;
public ?int $storeId;

private string $path;
private DatabaseManager $databaseManager;
private DataManager $dataManager;
private array $packageFile;
private string $tempName;
private string $extension;
private ?string $owner = null;
private DataModel|bool $data;
```

---

## Methods

| Method | Return | Description |
|---------|---------|-------------|
| `__construct(array $packageFile, ?int $storeId = null)` |  | Initializes installer with uploaded package data and optional store ID. |
| `setDataOwner(string $owner): self` | `self` | Defines data ownership scope (e.g., `"System"` or package name). |
| `uploadPackage(): self` | `self` | Uploads package file to a temporary location using `DataManager`. |
| `extractPackage(): self` | `self` | Extracts archive and builds a `Package` object from manifest. |
| `installPackage(): self` | `self` | Installs or updates the package and executes related install/update scripts. |
| `transferPackageFiles(): self` | `self` | Moves package files from temp folder to final destination under `/packages/`. |
| `extractData(): self` | `self` | Imports all files from `/data/` directory and updates package records. |
| `cleanUp(): void` | `void` | Deletes all temporary directories and uploaded archives. |

---

## Installation Process

The full installation workflow follows these steps:

1. **Upload** package file to a temporary directory.  
2. **Extract** the `.zip` archive.  
3. **Read** `manifest.json` and create the `Package` object.  
4. **Check** if the package already exists in the database.  
5. **Install** or **Update** package information.  
6. **Run scripts:**  
   - `install.php` → if implementing `IPackageInstall`  
   - `update.php` → if implementing `IPackageUpdate`  
7. **Move files** to `/packages/<name>/`.  
8. **Import data** (icons, media, documents).  
9. **Clean up** all temporary resources.

---

## Integration with Installers

When `install.php` or `update.php` files exist in the package root, they are executed automatically.

| File | Interface | Method | Description |
|------|------------|---------|-------------|
| `install.php` | `IPackageInstall` | `postInstall(int $packageID, string $packageName)` | Runs after a successful installation. |
| `update.php` | `IPackageUpdate` | `update(int $packageID, string $packageName)` | Runs automatically during a package update. |

---

## Example Usage

```php
$installer = new PackageInstaller($_FILES['package']);
$installer
    ->setDataOwner("System")
    ->uploadPackage()
    ->extractPackage()
    ->installPackage()
    ->transferPackageFiles()
    ->extractData()
    ->cleanUp();
```

---

## Data Extraction

When a package includes a `/data/` directory, the installer automatically processes all supported subfolders:

| Folder | Type | Description |
|---------|------|-------------|
| `/data/image/` | `EDataType::Image` | Images are uploaded and linked to the package. |
| `/data/icon/` | `EDataType::Icon` | Icons are linked to `awt_package.icon`. |
| `/data/document/` | `EDataType::Document` | Documents are stored in the data system. |
| `/data/audio/` | `EDataType::Audio` | Audio files are imported. |
| `/data/video/` | `EDataType::Video` | Video files are uploaded and referenced. |
| `/data/other/` | `EDataType::Other` | Miscellaneous files are stored in a general data group. |

---

## Summary

The **Package Installer** is the component responsible for introducing and maintaining packages within the AWT environment.  
It handles every stage - from file upload and manifest reading to database registration, script execution, and cleanup - ensuring reliable and consistent installation for both system and user packages.

