# View System

The **View System** in AWT defines how views are rendered, structured, and displayed to the user.  
It provides an extensible and event-driven architecture for generating HTML output, binding data, and supporting dynamic template logic.

The system consists of:

1. **IView** - defines the base interface for all view classes.  
2. **View** - handles template rendering, data binding, and DOM manipulation.  
3. **Controller** - integrates with the View system to handle routing, view rendering, and shared data logic.

---

## Overview

| Component | Responsibility |
|------------|----------------|
| `IView` | Defines the contract for all view classes. |
| `View` | Implements the rendering pipeline, including data preparation, template parsing, and final output generation. |
| `Controller` | Provides a unified entry point for rendering views and managing controller-specific logic. |

The **View System** is tightly integrated with the **Controller** class, allowing developers to manage data flow, routing, and rendering in a seamless, object-oriented manner.

---

## Interface: IView

> **Namespace:** `view\\interfaces`  
> **Depends on:** `view\\View`, `redirect\\Redirect`

### Purpose

`IView` defines the interface that all view controllers must implement.  
Each implementing class must provide an `index()` method - the default entry point for the view.

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `index(): View|Redirect` | `View|Redirect` | Handles the view’s default action. Returns either a rendered View or a Redirect to another route. |

---

### Example

```php
use view\\interfaces\\IView;
use view\\View;
use redirect\\Redirect;

class HomeView implements IView
{
    public function index(): View|Redirect
    {
        $view = new View();
        $view->viewDirectory = 'views/home/';
        $view->viewName = 'index';

        return $view->view(['title' => 'Welcome to AWT']);
    }
}
```

---

## Class: View

> **Namespace:** `view`  
> **Extends:** `render\\Render`  
> **Depends on:** `render\\TemplateEngine\\BladeOne`, `render\\events\\RenderReadyEvent`

### Purpose

The `View` class manages the full rendering process - from loading `.awt.php` templates to generating the final HTML output.  
It supports event-driven hooks (such as `RenderReadyEvent`) and integrates with AWT’s BladeOne-based template engine.

---

### Properties

```php
protected string $viewDirectory;   // Path to the view directory.
public string $viewName;           // Name of the view file to render.
private DOMDocument $page;         // DOM representation of the rendered view.
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `view(array $data = []): View` | `View` | Binds the given data to the view and initializes DOM creation. |
| `getViewContent(): string` | `string` | Loads and returns the raw content of the `.awt.php` view file. |
| `render(): string` | `string` | Compiles the view using BladeOne, injects bundled data, processes templates, and triggers `RenderReadyEvent`. |

---

### Rendering Pipeline

1. **View Initialization** - The view directory and file name are defined.  
2. **Data Bundling** - Provided data is stored and made available to templates.  
3. **Template Compilation** - The `.awt.php` file is processed via BladeOne with dynamic asset and package handling.  
4. **DOM Parsing** - The final HTML is parsed into a DOM structure.  
5. **Event Dispatching** - A `RenderReadyEvent` is fired, allowing additional runtime manipulations before output.  
6. **HTML Output** - The resulting HTML is returned as a string.

---

### Example

```php
use view\\View;

$view = new View();
$view->viewDirectory = 'views/user/';
$view->viewName = 'profile';

$html = $view->view([
    'username' => 'Stefan',
    'email' => 'stefan@example.com'
])->render();

echo $html; // Outputs rendered HTML content
```

---

## Integration with Controller

The **Controller** class extends the functionality of the **View** system by providing structured lifecycle management for rendering, routing, and event dispatching.  
It allows developers to focus on high-level application logic while maintaining full control over rendering and shared data between views.

### Example: Controller with View Integration

```php
final class SettingsController extends Controller
{
    public function index(array|string $params): View
    {
        $this->adminCheck();
        $this->setTitle("Settings");
        $this->eventDispatcher->dispatch($this->event);

        if($params["category"] == null) {
            $bundle["category"] = "General";
        } else {
            $bundle["category"] = $params["category"];
        }

        $set = $this->shared["AWT"]["Settings"];
        $bundle["settings"] = $set->getSettings();

        foreach ($bundle["settings"] as $key => $setting) {
            if($setting->category !== $bundle["category"]) {
                unset($bundle["settings"][$key]);
            }
            $bundle["cats"][] = $setting->category;
            $bundle["cats"] = array_unique($bundle["cats"], SORT_REGULAR);
        }

        return $this->view($this->getViewBundle($bundle));
    }
}
```

> **Tip:** Developers should primarily work with the **Controller** class when defining application views, as it provides access to both rendering and routing within the same lifecycle.

---

## Integration with Template Engine

The **View System** is powered by the `BladeOne` template engine, adapted for AWT’s `.awt.php` view syntax.  
It supports dynamic directives, asset mapping, and event-based DOM manipulation during the render phase.

---

## Summary

The **View System** provides a clean abstraction for rendering templates and managing view logic in AWT.  
By integrating closely with the **Controller**, developers benefit from:

- Consistent rendering across all modules  
- Simple data binding and template loading  
- Event-based rendering extensibility  
- Unified control over routing, shared data, and rendering