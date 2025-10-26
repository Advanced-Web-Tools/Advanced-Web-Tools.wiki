# AWT Configuration File (awt_config.php)

## Overview

The `awt_config.php` file defines **core configuration constants and PHP environment settings** used throughout the **AWT Framework**.  
It is one of the first files loaded during system initialization (via the main bootstrap script).

This file controls framework versioning, debugging, security settings, and PHP runtime parameters.

---

## Defined Constants

| Constant | Default Value | Description |
|-----------|----------------|-------------|
| `AWT_VERSION` | `"24.10.5"` | Defines the current version of the AWT framework. Used internally for package compatibility checks and version tracking. |
| `PACKAGE_MAX_LOAD_TRY` | `5` | Specifies how many times the system will retry loading a package before giving up or throwing an error. |
| `DEBUG` | `false` | Enables or disables debug mode. When `true`, all errors and warnings are displayed for development purposes. |
| `SHOW_SQL_CONNECTIONS_CALLS` | `false` | When enabled, logs all SQL connection and query calls for debugging database activity. |
| `REMOTE_INSTALL_FOR_DEVS` | `false` | Allows remote package installation in developer mode. **Must never be enabled in production.** |
| `DEV_SECRET` | `"12345678"` | Developer secret key used for authenticating remote package installations. Should be replaced with a secure, random key in development. |

---

## Developer Installation Settings

```php
/**
 * # WARNING: Setting this to TRUE enables remote package installations.
 *
 * This setting is intended for development purposes only.
 * It MUST remain FALSE in production environments to ensure security.
 *
 * In order for this to work please also set `DEBUG = true;`.
 */
const REMOTE_INSTALL_FOR_DEVS = false;
const DEV_SECRET = "12345678";
```

### Description

| Setting | Explanation |
|----------|--------------|
| `REMOTE_INSTALL_FOR_DEVS` | Enables `/dev/install` endpoint for uploading and installing packages remotely. Used exclusively during development. |
| `DEV_SECRET` | Must match the secret sent with the installation request to authorize remote package installation. |

> **Security Warning:**  
> Both constants must remain **disabled or changed** in any production deployment to prevent unauthorized package uploads.

---

## PHP Runtime Configuration

### Implementation

```php
ini_set("post_max_size", "512M");
ini_set("upload_max_filesize", "512M");
ini_set("max_execution_time", "300");
ini_set("max_input_time", "300");
```

### Description

These directives increase PHP’s operational limits to support large package uploads and long-running installation or rendering processes.

| Directive | Value | Description |
|------------|--------|-------------|
| `post_max_size` | `512M` | Maximum allowed size for POST requests (affects file uploads). |
| `upload_max_filesize` | `512M` | Maximum file size allowed for uploaded files. |
| `max_execution_time` | `300` | Maximum time in seconds a PHP script can run before termination. |
| `max_input_time` | `300` | Maximum time in seconds PHP will spend parsing input data. |

---

## Error Reporting Behavior

### Development Mode (`DEBUG = true`)

```php
if (DEBUG) {
    ini_set('display_startup_errors', 1);
    ini_set('display_errors', 1);
    error_reporting(E_ALL ^ E_DEPRECATED ^ E_WARNING ^ E_NOTICE);
}
```

| Directive | Description |
|------------|-------------|
| `display_startup_errors` | Enables display of startup errors during PHP initialization. |
| `display_errors` | Enables display of runtime errors. |
| `error_reporting` | Shows all errors except deprecated warnings, PHP notices, and minor warnings. |

### Production Mode (`DEBUG = false`)

```php
else {
    error_reporting(0);
    ini_set('display_errors', 0);
}
```

| Directive | Description |
|------------|-------------|
| `error_reporting(0)` | Disables all error output. |
| `display_errors = 0` | Hides runtime errors from end-users for security and user experience reasons. |

---

## Summary

| Category | Purpose |
|-----------|----------|
| **Versioning** | Tracks AWT core version (`AWT_VERSION`). |
| **Package Handling** | Controls retry logic for package loading (`PACKAGE_MAX_LOAD_TRY`). |
| **Debugging** | Enables verbose error reporting when developing locally. |
| **Developer Tools** | Allows safe remote installation in dev mode (`REMOTE_INSTALL_FOR_DEVS`). |
| **Runtime Limits** | Adjusts PHP upload and execution parameters for large data handling. |
| **Error Policy** | Ensures full transparency in development, full silence in production. |

---

## Example Workflow

1. During initialization, the framework reads `awt_config.php` before any jobs or autoloaders.  
2. Based on `DEBUG`, it configures PHP’s runtime error behavior.  
3. Constants defined here are referenced by:
   - The **bootstrap system** for environment control.  
   - The **package installer** for developer mode validation.  
   - The **router** and **event system** for conditional logging or debugging.  

---

## Best Practices

- Always set `DEBUG = false` and `REMOTE_INSTALL_FOR_DEVS = false` in production.  
- Replace the default `DEV_SECRET` with a unique, secure key when developing.  
- Adjust memory and file size limits based on hosting environment capabilities.  
- Never expose internal error details to users — rely on AWT’s error templates for output.

---

### Example (Safe Production Configuration)

```php
const DEBUG = false;
const REMOTE_INSTALL_FOR_DEVS = false;
const DEV_SECRET = "";
error_reporting(0);
ini_set('display_errors', 0);
```

This configuration ensures maximum security and stability in production deployments of the AWT framework.

# Database configuration (`awt_db.php`)

Constant | Type | Description
-- | -- | --
DB_HOSTNAME | string | The hostname or IP address of the database server. Commonly set to "localhost" when the database runs on the same machine as AWT.
DB_USERNAME | string | The username used to authenticate with the database server.
DB_PASSWORD | string | The password associated with the database user. Should always be kept secure and never exposed publicly.
DB_NAME | string | The name of the database that AWT connects to. All framework and package tables are stored here.
DB_TYPE | string | Specifies the database driver type for PDO. Typical value is "mysql", but other supported drivers include "pgsql" (PostgreSQL) or "sqlite".



