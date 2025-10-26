# ObjectHandler

> **Namespace:** `object`

The **ObjectHandler** class provides a lightweight and dynamic mechanism for instantiating PHP objects directly from class files at runtime.  
It is primarily used within the AWT framework to dynamically load and create class instances for packages, runtimes, and other modular components.

---

## Overview

The `ObjectHandler` scans for new class declarations that appear after including a specified PHP file.  
It then identifies the first **non-abstract** class declared in that file and creates an instance of it.

This allows dynamic runtime class creation without needing to know the exact class name beforehand.

---

## Purpose

- Dynamically load PHP classes from disk.  
- Automatically detect and instantiate newly declared classes.  
- Provide a generic and safe interface for runtime object creation.  
- Used internally by **RuntimeHandler**, **Loader**, and **PackageManager** during AWT package initialization.

---

## Method Summary

### `createObjectFromFile(string $filename): ?object`

**Description:**  
Creates an object instance from a given PHP file containing a class declaration.

**Parameters:**
| Name | Type | Description |
|------|------|--------------|
| `$filename` | `string` | Path to the PHP file containing the class declaration. |

**Returns:**  
An instance of the newly declared class (`object`) or `null` if no suitable class is found.

**Throws:**  
`Exception` if the file does not exist.

---

## Implementation

```php
public static function createObjectFromFile(string $filename): ?object
{
    if (!file_exists($filename)) {
        throw new Exception("File not found: $filename");
    }

    $beforeClasses = get_declared_classes();

    include_once $filename;

    $afterClasses = get_declared_classes();

    $newClasses = array_diff($afterClasses, $beforeClasses);

    foreach ($newClasses as $className) {
        $reflection = new \ReflectionClass($className);

        if (!$reflection->isAbstract()) {
            return $reflection->newInstance();
        }
    }

    return null;
}
```

---

## Execution Flow

1. **Class State Snapshot** - Before including the file, the function records all currently declared classes.  
2. **File Inclusion** - The specified PHP file is included using `include_once`.  
3. **Class Discovery** - After inclusion, the function compares the new list of declared classes to identify any new ones.  
4. **Reflection Analysis** - Each new class is inspected via PHP’s Reflection API.  
5. **Object Creation** - The first non-abstract class found is instantiated and returned.

---

## Example Usage

```php
use object\ObjectHandler;

try {
    $instance = ObjectHandler::createObjectFromFile('/path/to/MyClass.php');
    if ($instance) {
        echo "Instance of " . get_class($instance) . " created successfully.";
    } else {
        echo "No valid class found in file.";
    }
} catch (Exception $e) {
    echo "Error: " . $e->getMessage();
}
```

---

## Notes

- Abstract classes are skipped automatically.  
- Multiple class declarations in a single file are supported; only the first non-abstract class is instantiated.  
- This class provides a foundational mechanism for **runtime object discovery** in the AWT ecosystem.

---