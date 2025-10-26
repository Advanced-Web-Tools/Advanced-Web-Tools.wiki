# Controllers

Controllers in **AWT** define the logic layer that handles user requests and prepares data for rendering.  
They are lightweight, and designed to operate seamlessly within AWT’s framework.

---

## Controller Structure

Each controller in AWT extends the base `Controller` class and implements the `IController` interface.  
This ensures a consistent code across all runtime packages and full compatibility with the event and routing systems.

| File | Description |
|------|--------------|
| `IController.php` | Defines the required methods and structure for controller behavior. |
| `Controller.php` | Implements core functionality such as path resolution, view management, and controller initialization. |

---

## IController Interface

> **Namespace:** `controller\interfaces`  
> **Depends on:** `view\View`, `redirect\Redirect`

The `IController` interface defines the mandatory contract that all controller classes must follow within AWT.  
It ensures predictable behavior for path management, routing, and view handling.

### Methods

| Method | Description |
|--------|--------------|
| `setRootPath(string $rootDirPath): void` | Defines the controller’s root directory path, used for resolving internal resources and views. |
| `setViewPath(string $viewDirPath): void` | Specifies the relative path to the view directory where the controller’s templates are stored. |
| `index(array|string $params): View\Redirect` | Default action method for controllers. Handles incoming parameters and returns either a rendered view or a redirect response. |

---

## Controller Class

> **Namespace:** `controller`  
> **Implements:** `IController`  
> **Extends:** `view\View`

The abstract `Controller` class provides a concrete implementation of `IController` and integrates with AWT’s view rendering system.  
It defines a standardized environment for controller operation — including root path setup, view directory management, and controller naming.

### Properties

| Property | Type | Description |
|-----------|------|-------------|
| `$controllerName` | `string` | Logical name of the controller (used for routing and identification). |
| `$rootDirPath` | `string` | The base directory from which the controller operates. |
| `$shared` | `array` | Shared variables or objects accessible across multiple controllers and runtimes. Needs to be passed manually.|

---

### Methods

| Method | Description |
|--------|--------------|
| `setRootPath(string $rootDirPath): void` | Sets the root directory path, defining the base location for all view and resource resolution. |
| `setViewPath(string $path): void` | Constructs the full path to the controller’s view directory by concatenating the root directory and relative path. |
| `setName(string $name): void` | Assigns a logical name to the controller for identification within the runtime. |

---

## Example

```php
final class DashboardController extends Controller
{
    public function index(array|string $params): View|Redirect
    {
        $data = [
            "title" => "Admin Dashboard",
            "user" => "Administrator"
        ];

        return $this->view($data);
    }
}
```

---

## Summary

AWT controllers serve as the **primary interaction layer** between the routing system and the view renderer.  
Controllers also inherit view-handling capabilities from the `View` class, providing out-of-the-box support for dynamic rendering and content displaying.

