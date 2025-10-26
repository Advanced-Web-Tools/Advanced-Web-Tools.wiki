# AWT Bootstrap Sequence

## Overview

This file serves as the **primary initializer** for **AWT (Advanced Web Tools)**.  
It orchestrates the startup process, which includes:

1. Loading environment definitions and configuration.  
2. Initializing autoloaders, settings, and domain constants.  
3. Optionally handling developer-side remote package installation.  
4. Loading packages and initializing the router.  
5. Rendering or redirecting to the target page.

---

## 1. Initialization and Requirements

```php
global $settings;
require_once './awt_dirMap.php';
require_once './awt_config.php';
require_once JOBS . 'loaders' . DIRECTORY_SEPARATOR . 'awt_autoLoader.php';
require_once JOBS . 'awt_settings.php';
require_once JOBS . "awt_domainBuilder.php";
require_once FUNCTIONS . 'awt_errorHandler.fun.php';
```

### Explanation

| Step | Description |
|------|--------------|
| 1 | Declares the `$settings` variable as global, allowing it to be shared across components. |
| 2 | Includes the **directory map** (`awt_dirMap.php`) defining paths like `JOBS`, `FUNCTIONS`, `PACKAGES`. |
| 3 | Includes the **main configuration file** (`awt_config.php`), defining constants such as `DEBUG`, `REMOTE_INSTALL_FOR_DEVS`, and `DEV_SECRET`. |
| 4 | Loads **autoloader job**, enabling automatic class loading. |
| 5 | Executes **settings initialization job**, loading AWT configuration values from the database. |
| 6 | Runs **domain builder**, defining `HOSTNAME`. |
| 7 | Registers the **global error handler** for template-based error output. |

---

## 2. Namespace Imports

```php
use event\EventDispatcher;
use packages\installer\PackageInstaller;
use packages\manager\loader\Loader;
use redirect\Redirect;
use router\events\EDynamicRouteListener;
use router\manager\RouterManager;
use setting\Config;
```

These imports prepare core AWT classes for event management, package installation, routing, and configuration handling.

---

## 3. Developer Remote Installation (Optional)

```php
if (DEBUG && REMOTE_INSTALL_FOR_DEVS && $_SERVER['REQUEST_METHOD'] == 'POST' && $_SERVER['REQUEST_URI'] == '/dev/install') {
    if (!isset($_FILES["package"]) || DEV_SECRET != $_POST["devSecret"]) {
        die(WEB_NAME . ": Wrong dev secret, or missing file.");
    }

    $installer = new PackageInstaller($_FILES["package"]);
    
    try {
        $installer->
        setDataOwner("AWT")->
        uploadPackage()->
        extractPackage()->
        installPackage()->
        transferPackageFiles()->
        extractData()->
        cleanUp();
    } catch (Throwable $e) {
        die($e->getMessage());
    }

    die("Installed on " . Config::getConfig("AWT", "Website Name")->getValue());
}
```

### Description

Allows **remote installation of packages** in developer environments.

| Step | Description |
|------|--------------|
| 1 | Validates POST request at `/dev/install` and checks `DEV_SECRET`. |
| 2 | Instantiates `PackageInstaller` with uploaded file. |
| 3 | Executes full package installation pipeline. |
| 4 | Confirms installation success. |

> **Security:** Restricted to debug/dev mode only.

---

## 4. Package Initialization

```php
$packages = new Loader();
$shared["AWT"]["Settings"] = $settings;
$packages->sharedObjects = $shared;
```

The `Loader` initializes all runtime packages, sharing `$settings` globally.

| Variable | Purpose |
|-----------|----------|
| `$packages` | Instance of package loader. |
| `$shared` | Shared global data storage for all modules. |

---

## 5. Router and Event Dispatcher

```php
$router = new RouterManager();
$eventDispatcher = new EventDispatcher();

$router->eventDispatcher = $eventDispatcher;

$dynamicRouteEvent = new EDynamicRouteListener();
$dynamicRouteEvent->addManager($router);

$eventDispatcher->addListener("route.dynamic.add", $dynamicRouteEvent);
$packages->eventDispatcher = $eventDispatcher;
```

| Component | Role |
|------------|------|
| `RouterManager` | Manages URL routes and maps requests to controllers. |
| `EventDispatcher` | Dispatches framework-level events. |
| `EDynamicRouteListener` | Handles dynamic route addition via events. |

---

## 6. Package Loading

```php
if (Config::getConfig("AWT", "use packages")->getValue() == 'true') {
    try {
        $packages->load();
    } catch (Exception $e) {
        die($e->getMessage());
    }
}
```

### Description
Checks `use packages` setting and loads all registered packages when enabled.

| Step | Description |
|------|--------------|
| 1 | Reads AWT config flag `use packages`. |
| 2 | Calls `$packages->load()` to initialize package runtime data. |
| 3 | Handles load exceptions safely. |

---

## 7. Router Activation and Page Rendering

```php
$shared = $packages->sharedObjects;

$router->eventDispatcher = $packages->eventDispatcher;

foreach ($packages->routers as $route) {
    $router->loadRouters($route->getRouters());
}

$page = $router->startRouter();
$page->eventDispatcher = $eventDispatcher;
```

### Description

| Step | Description |
|------|--------------|
| 1 | Syncs event and shared objects. |
| 2 | Loads routers from each active package. |
| 3 | Starts the main routing process. |

---

## 8. Rendering and Redirect Handling

```php
try {
    if ($page instanceof Redirect) {
        $redirect = $page->getRedirectTo();
        header("Location: $redirect");
        exit();
    }

    $doc = $page->render();
} catch (Exception $e) {
    die("Internal error: " . $e->getMessage());
}

$redirect = new Redirect();
$redirect->setLast();

die($doc);
```

| Step | Action |
|------|---------|
| 1 | If result is `Redirect`, sends HTTP redirect. |
| 2 | Otherwise, renders the HTML page. |
| 3 | Updates breadcrumb via `setLast()`. |
| 4 | Outputs final document. |

---

## Summary

| Stage | Purpose |
|--------|----------|
| **Configuration Loading** | Loads base constants, autoloaders, settings, and domain definitions. |
| **Developer Installer** | Enables dev-mode package installation. |
| **Event System** | Registers dynamic route and package event listeners. |
| **Package Loader** | Loads and initializes installed packages. |
| **Routing** | Routes requests to appropriate controllers. |
| **Rendering** | Renders HTML or performs redirection. |

---

### Execution Flow

```
→ Load Core Configs
→ Initialize Autoloader
→ Load Settings & Domain
→ Register Error Handler
→ (Optional) Dev Package Install
→ Initialize Router & Events
→ Load Packages
→ Start Router
→ Render or Redirect
→ Send Response
```

---

### Summary Insight

This script acts as the **AWT kernel bootstrap** - assembling all core systems before execution.  
By the time routing starts, **packages, events, and settings** are fully initialized, providing a stable environment for the CMS and framework runtime.
