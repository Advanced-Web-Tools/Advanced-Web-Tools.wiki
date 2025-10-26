# Data Manager

The **Data Manager** is responsible for managing all file-based data in AWT, including uploads, storage, ownership tracking, and cleanup.  
It coordinates data between the file system and the `awt_data` database table, ensuring that files are properly registered and accessible by their owners.

---

## Purpose

| Function | Description |
|-----------|--------------|
| Data Retrieval | Fetches data records from the database and builds `DataModel` instances. |
| File Upload | Uploads and registers new files under packages, users, or the system. |
| Directory Management | Creates and deletes owner-specific data folders. |
| Purging | Removes all data associated with a package or user. |
| Deletion | Deletes individual data items and their database entries. |

---

## Class Information

> **Class:** `DataManager`  
> **Namespace:** `data`  
> **Depends on:** `DatabaseManager`, `DataModel`, `EDataType`, `EDataOwnerType`

---

## Properties

```php
public array $data = [];
private DatabaseManager $database;
```

---

## Methods

| Method | Return | Description |
|---------|---------|-------------|
| `__construct()` |  | Initializes the database connection. |
| `fetchData(?int $id = null): self` | `self` | Fetches all data or a single record by ID and builds `DataModel` objects. |
| `fetchByOwnerId(int $id): self` | `self` | Fetches all data entries that belong to a specific owner. |
| `addDataToArray(DataModel $data, ?int $id = null): self` | `self` | Adds a `DataModel` instance to the internal `$data` array. |
| `getData(?int $id = null): array|DataModel` | `array|DataModel` | Returns either all stored data or a specific item by ID. |
| `uploadData(array $file, string $fileName, string $dataType, string $ownerType = "System", string $ownerName = "AWT", bool $local = false): DataModel|bool` | `DataModel|bool` | Uploads and registers a new data file, linking it to its owner. |
| `deleteOwnerDirectories(string $name): bool` | `bool` | Removes all directories for a given owner name (audio, image, etc.). |
| `createOwnerDirectories(string $name): void` | `void` | Creates standard directory structure for an owner if not present. |
| `purgeByOwnerId(int $id): bool` | `bool` | Deletes all data, files, and database entries linked to a given owner ID. |
| `deleteData(int $dataId): bool` | `bool` | Deletes a single data record and its corresponding file. |

---

## Directory Structure

When a package, system, or user owns data, the following directory structure is created automatically:

```
awt_data/
└── media/
    ├── packages/
    │   ├── image/
    │   ├── video/
    │   ├── audio/
    │   ├── icon/
    │   ├── document/
    │   └── other/
    └── uploads/
```

---

## Data Upload Process

### 1. Insert Metadata
Each uploaded file is recorded in the `awt_data` table with the following structure:

| Field | Description |
|--------|-------------|
| `id` | Auto-increment primary key. |
| `ownerType` | Specifies whether the file belongs to the System, User, or Package. |
| `ownerName` | The name of the owning entity (e.g., package name). |
| `ownerId` | The database ID of the owner. |
| `dataName` | The file name. |
| `dataType` | File type (e.g., image, video, document). |

### 2. Move File
After registration, the file is moved or renamed to its final location based on ownership type.

### 3. Return Data Model
A `DataModel` object is returned for programmatic access and manipulation.

---

## DataModel Class

> **Class:** `DataModel`  
> **Namespace:** `data\\models`  
> **Extends:** `model\\Model`  

### Purpose

`DataModel` represents a single record in the `awt_data` table and provides path resolution, deletion, and metadata handling for each file.

---

### Properties

```php
public ?int $id;
public ?string $file_location = null;
public ?string $dataName = null;
public ?string $dataType = null;
public ?int $ownerId = null;
public ?string $ownerName = null;
public ?string $ownerType = null;
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `__construct(?int $id = null)` |  | Loads record by ID and builds file path. |
| `buildFromArray(array $array): self` | `self` | Populates the model from an associative array. |
| `getLocation(bool $local = false): string` | `string` | Returns absolute or relative file path. |
| `deleteData(): bool` | `bool` | Deletes the data file from disk and its database entry. |

---

### File Path Resolution

Depending on the `ownerType`, files are stored in different locations:

| Owner Type | Path |
|-------------|------|
| `System` | `awt_data/<dataType>/<file>` |
| `User` | `awt_data/media/uploads/<dataType>/<file>` |
| `Package` | `awt_data/media/packages/<dataType>/<ownerName>/<file>` |

---

## Enumerations

### `EDataOwnerType`

```php
enum EDataOwnerType {
    case User;
    case System;
    case Package;
}
```

### `EDataType`

```php
enum EDataType {
    case Image;
    case Icon;
    case Audio;
    case Document;
    case Video;
    case Cache;
    case TempData;
    case Other;
}
```

---

## Example

```php
$dataManager = new DataManager();
$file = $_FILES['upload'];

$uploaded = $dataManager->uploadData(
    $file,
    $file['name'],
    EDataType::Image,
    EDataOwnerType::Package,
    'AWTTheme'
);

if ($uploaded instanceof DataModel) {
    echo "Uploaded file stored at: " . $uploaded->getLocation();
}
```

---

## Summary

The **Data Manager** serves as the bridge between the AWT database and file system.  
It provides consistent access, organization, and cleanup of all stored data across packages, users, and the system.  
Every file in AWT — from icons to media assets — is tracked and managed through this unified component.