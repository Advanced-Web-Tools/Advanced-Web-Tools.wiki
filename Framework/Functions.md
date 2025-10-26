# AWT Functions Library

The **AWT Functions** contains all global framework-level functions used during system initialization, error handling, and runtime execution.  
All functions are located within the directory:

```
awt_src/functions/
```

These functions are part of the AWT core and are automatically loaded during startup. They provide key functionality such as class autoloading, domain resolution, and global error handling.

---

## Overview

| File | Purpose |
|------|----------|
| `awt_autoLoader.fun.php` | Handles automatic class loading from core and package namespaces. |
| `awt_ErrorHandler.fun.php` | Provides global error handling for fatal runtime exceptions. |
| `awt_GetDomain.fun.php` | Returns the current domain name and path configuration. |

---

## 1. File: `awt_autoLoader.fun.php`

### Purpose
Defines the **AWT Autoloader**, which dynamically includes class files based on their namespace and directory location.  
This allows seamless loading of classes from both **core framework directories** and **runtime packages**.

### Implementation

```php
spl_autoload_register(function ($classname): void {
    $class = str_replace('\\', DIRECTORY_SEPARATOR, $classname);
    if (file_exists(CLASSES . $class . '.php')) {
        include_once CLASSES . $class . '.php';
    } else if (file_exists(PACKAGES . $class . ".php")) {
        include_once PACKAGES . $class . '.php';
    } else {
        echo "Failed to load class: " . $class . "\n";
        exit();
    }
});
```

### Behavior

| Step | Description |
|------|--------------|
| 1 | Converts namespace separators (`\\`) to directory separators compatible with the OS. |
| 2 | Attempts to locate and load the class from the **core CLASSES directory**. |
| 3 | If not found, searches within the **PACKAGES directory**. |
| 4 | If no match is found, the system halts and prints an error message identifying the missing class. |

### Scope
- **Global**, automatically loaded at runtime.  
- **Location:** `awt_src/functions/awt_autoLoader.fun.php`

---

## 2. File: `awt_ErrorHandler.fun.php`

### Purpose
Defines the global **fatal error handler** for the AWT runtime.  
Ensures that all critical errors are displayed using AWT’s `BladeOne` templating engine instead of PHP’s native error output.

### Implementation

```php
use render\TemplateEngine\BladeOne;

function handle_fatal(): void
{
    $last = error_get_last();
    if ($last && $last['type'] === E_ERROR) {
        $engine = new BladeOne(ROOT, CACHE, BladeOne::MODE_SLOW);
        $engine->setFileExtension(".awt.php");

        $data = DEBUG ? ["error" => $last['message']] : [];

        echo $engine->run("error", $data);
        exit;
    }
}

register_shutdown_function("handle_fatal");
```

### Behavior

| Step | Description |
|------|--------------|
| 1 | Registers a shutdown function to handle fatal errors at script termination. |
| 2 | Captures the last occurred error using `error_get_last()`. |
| 3 | If the error type is `E_ERROR`, it initializes the **BladeOne template engine** to render the error page. |
| 4 | When `DEBUG` mode is active, it includes the error message in the rendered output. |
| 5 | Outputs the generated error view and stops execution gracefully. |

### Example Error View

```php
<!-- views/error.awt.php -->
<html>
<head><title>Application Error</title></head>
<body>
    <h2>An error has occurred</h2>
    @if(isset($error))
        <pre>{{ $error }}</pre>
    @endif
</body>
</html>
```

### Scope
- **Global**, active throughout the framework lifecycle.  
- **Location:** `awt_src/functions/awt_ErrorHandler.fun.php`

---

## 3. File: `awt_GetDomain.fun.php`

### Purpose
Returns the base domain name of the current request.  
This function automatically detects the active protocol (HTTP/HTTPS) and appends the configured hostname path from the AWT system settings.

### Implementation

```php
use setting\Config;

function getDomainName(): ?string
{
    $scheme = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? 'https' : 'http';
    $host = $_SERVER['HTTP_HOST'];
    return $scheme . "://" . $host . Config::getConfig("AWT", "hostname path")->getValue();
}
```

### Behavior

| Step | Description |
|------|--------------|
| 1 | Detects the current connection protocol (HTTP or HTTPS). |
| 2 | Reads the domain name from `$_SERVER['HTTP_HOST']`. |
| 3 | Fetches the hostname path from the AWT configuration using the `Config` class. |
| 4 | Returns the complete base URL (e.g., `https://example.com/awt/`). |

### Example

```php
echo getDomainName();
// Output example: https://example.com/awt/
```

### Scope
- **Global**, available across all framework modules and packages.  
- **Location:** `awt_src/functions/awt_GetDomain.fun.php`

---

## Summary

The **AWT Functions Library** defines a collection of foundational global functions required for AWT’s initialization and runtime behavior.  
All function files live under `awt_src/functions/`.

| Function File | Description | Scope |
|----------------|-------------|--------|
| `awt_autoLoader.fun.php` | Dynamically loads framework and package classes. | Global |
| `awt_ErrorHandler.fun.php` | Manages fatal error handling using the template engine. | Global |
| `awt_GetDomain.fun.php` | Returns base domain and configured path for current environment. | Global |

---

**Integration Note:**  
These functions are automatically included during system boot and do not require manual import. They provide essential infrastructure for the AWT runtime, ensuring smooth class resolution, safe error handling, and consistent URL generation.

