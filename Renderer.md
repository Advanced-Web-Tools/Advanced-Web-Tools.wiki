# Render System

The **Render System** in AWT provides the foundation for generating, manipulating, and delivering HTML output.  
It manages template loading, DOM manipulation, and event dispatching during the rendering phase.  

This system serves as the core layer that powers AWT's **View** and **Controller** components.

---

## Overview

| Component | Responsibility |
|------------|----------------|
| `Render` | Handles DOM creation, manipulation, and template merging. |
| `RenderReadyEvent` | Signals the completion of the rendering process. |

---

## Class: Render

> **Namespace:** `render`  
> **Depends on:** `event\\EventDispatcher`, `render\\events\\RenderReadyEvent`, `render\\TemplateEngine\\BladeOne`

### Purpose

The `Render` class manages all low-level operations related to rendering HTML content.  
It enables loading templates, injecting dynamic content, manipulating DOM nodes, and dispatching events once rendering is complete.

---

### Properties

```php
public array $routes = [];               // Routing definitions for rendered components.
public string $localAssetPath;           // Path to local assets used in the rendering process.
public array $bundle;                    // Holds data bound to the view for rendering.
protected DOMDocument $dom;              // Represents the HTML DOM being rendered.
public EventDispatcher $eventDispatcher; // Handles event dispatching for render lifecycle.
public string $packageName;              // The package name related to this rendering context.
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `createDocument(string $html = "<html lang=''></html>"): DOMDocument` | `DOMDocument` | Creates a new DOMDocument and loads the specified HTML content. |
| `loadTemplate(): void` | `void` | Loads a base template when the view extends another template. |
| `getDom(): DOMDocument` | `DOMDocument` | Returns the current DOM document. |
| `replaceElementsByClassname(string $classname, DOMDocument $newElement): void` | `void` | Replaces all elements in the DOM that match the given class name. |
| `insertAfterByClassname(string $classname, DOMDocument $html): void` | `void` | Inserts new content immediately after elements matching the given class name. |
| `insertBeforeByClassname(string $classname, DOMDocument $html): void` | `void` | Inserts new content before elements matching the given class name. |
| `insertIntoByClassname(string $classname, DOMDocument $html): void` | `void` | Appends new content inside elements matching the given class name. |
| `addToBundle(string $key, string $value): void` | `void` | Adds a key-value pair to the render data bundle. |
| `createBundleObjects(): void` | `void` | Converts all bundle keys into object properties for easier template access. |

---

### Example

```php
use render\\Render;

o$renderer = new Render();
$renderer->createDocument('<html><body><div class="content"></div></body></html>');

$newElement = new DOMDocument();
$newElement->loadHTML('<p>Hello World!</p>');

$renderer->insertIntoByClassname('content', $newElement);

echo $renderer->getDom()->saveHTML();
```

---

### DOM Manipulation

The **Render** class provides a flexible DOM API for advanced HTML manipulation:

- **`replaceElementsByClassname`** — swaps existing elements with new content.  
- **`insertBeforeByClassname`** — injects HTML before a target element.  
- **`insertAfterByClassname`** — appends HTML after a target element.  
- **`insertIntoByClassname`** — nests new content inside existing elements.

These methods are fully compatible with AWT’s templating system and are often used during event-driven rendering.

---

## Event: RenderReadyEvent

> **Namespace:** `render\\events`  
> **Implements:** `event\\interfaces\\IEvent`

### Purpose

The `RenderReadyEvent` is dispatched when the rendering process completes.  
It provides access to the renderer instance, enabling dynamic manipulation or asset injection at runtime.

---

### Properties

```php
public Render $renderer; // The renderer instance that triggered the event.
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `getName(): string` | `string` | Returns the event name — `renderer.ready`. |
| `bundle(): array` | `array` | Returns an associative array containing the `renderer` instance. |

---

### Example

```php
use render\\events\\RenderReadyEvent;

$event = new RenderReadyEvent();
$event->renderer = $renderer;

$dispatcher->dispatch($event);
```

---

## Integration with View System

The **Render** class is the base for the AWT **View System**, providing core DOM and rendering logic.  
Views and Controllers extend `Render` functionality to create dynamic, event-driven templates with full support for:

- HTML manipulation  
- Dynamic data binding  
- Runtime event dispatching  
- Template inheritance through BladeOne

---

## Summary

The **Render System** is the backbone of AWT’s rendering pipeline.  
It provides a structured approach to building and manipulating HTML documents, seamlessly integrated with the event system.  
Through the `RenderReadyEvent`, developers can extend the rendering process with custom logic or event listeners, making it a critical component for all AWT visual output.