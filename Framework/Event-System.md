# Event System

The **Event System** enables, event-driven communication between packages.  
It forms the foundation for **asynchronous, decoupled execution** across the framework.

> Note: This actually is not non-blocking, due to PHP's limitations. This is more like a hook system.
---

## Overview

AWT’s event mechanism is minimalistic yet powerful.  
It is composed of three key components:

| Component | Description |
|------------|-------------|
| `EventDispatcher` | Core dispatcher responsible for registering and invoking event listeners. |
| `IEvent` | Interface defining the structure of event objects (name and bundled data). |
| `IEventListener` | Interface defining event listener behavior and event handling logic. |

Each component ensures **event-based execution** across runtime instances while maintaining predictable control flow.

---

## EventDispatcher

> **Class:** `EventDispatcher`  
> **Namespace:** `event`

The `EventDispatcher` class manages the full life cycle of event communication - from registration to broadcasting and response aggregation.

### Responsibilities

- Register listeners under event names.  
- Dispatch events to all registered listeners.  
- Collect and return listener responses.  
- Ensure event order execution.

### Properties

```php
protected array $listeners = [];  // Holds all event listeners grouped by event name.
```

### Methods

| Method | Description |
|--------|--------------|
| `addListener(string $eventName, IEventListener $listener): void` | Registers an event listener for a given event. |
| `dispatch(IEvent $event): array` | Dispatches the given event to all listeners and returns their responses. |

### Example

```php
use event\EventDispatcher;
use event\interfaces\IEvent;
use event\interfaces\IEventListener;

$dispatcher = new EventDispatcher();

$dispatcher->addListener('onPackageLoad', new class implements IEventListener {
    public function handle(IEvent $event): array {
        return ['Loaded: ' . $event->getName()];
    }
});

$result = $dispatcher->dispatch(new class('onPackageLoad') implements IEvent {
    public function __construct(private string $name) {}
    public function getName(): string { return $this->name; }
    public function bundle(): array { return []; }
});

print_r($result);
```

---

## IEvent Interface

> **Interface:** `IEvent`  
> **Namespace:** `event\interfaces`

Defines the contract for all event objects passed through the dispatcher.  
An event encapsulates a **name** and optional **data payload** (`bundle`).

### Methods

| Method | Return |
|--------|---------|
| `getName(): string` | Returns the event’s identifier name. |
| `bundle(): array` | Returns bundled event data. |

### Example Implementation

```php
use event\interfaces\IEvent;

class PackageEvent implements IEvent {
    public function __construct(private string $name, private array $data = []) {}
    public function getName(): string { return $this->name; }
    public function bundle(): array { return $this->data; }
}
```

---

## IEventListener Interface

> **Interface:** `IEventListener`  
> **Namespace:** `event\interfaces`

Defines the behavior of event listeners.  
Each listener is a callable component that responds to a dispatched event.

### Methods

| Method | Parameters | Returns | Description |
|--------|-------------|----------|--------------|
| `handle(IEvent $event): array` | `$event` - event instance | `array` | Handles an event and optionally returns data. |

### Example Implementation

```php
use event\interfaces\IEvent;
use event\interfaces\IEventListener;

class LogListener implements IEventListener {
    public function handle(IEvent $event): array {
        file_put_contents('events.log', $event->getName() . PHP_EOL, FILE_APPEND);
        return ['logged' => true];
    }
}
```

---

## Flow of Execution

1. **Register Listeners** - via `addListener()` in the `EventDispatcher`.  
2. **Create Event** - instantiate a class implementing `IEvent`.  
3. **Dispatch Event** - pass it to `dispatch()` which calls all registered listeners.  
4. **Handle Responses** - collect and return listener responses.

```php
$dispatcher = new EventDispatcher();
$dispatcher->addListener('user.login', new LogListener());

$event = new PackageEvent('user.login', ['username' => 'admin']);
$responses = $dispatcher->dispatch($event);
```

**Result:**  
All listeners for `user.login` are executed in the order they were registered.



---

## Integration in AWT Runtime

The event system is deeply integrated into the **RuntimeHandler** and **RuntimeAPI** layers.  
It is used for signaling between packages, notifying system state changes, and invoking specific actions.
Most of the events are provided from other packages. To know what event you need to listen to. Please contact package developer, or look at the source code / wiki. 

## Available events out-of-the-box

### Framework events

| Event | Class | Provided methods | Bundled data |
|--------|-------------|----------|--------------|
| route.dynamic.add | EDynamicRoute | `addRoute(Router $router)` | Array of `Router` |
| router.enter | RouteEnterEvent | / | path, action, controller => `Controller` |
| renderer.ready | RenderReadyEvent | / | renderer => `Renderer` |

### CMS Events

| Event | Package | Class| Provided methods | Bundled data |
|--------|-------------|----------|--------------|--------------|
| menu.request | Dashboard  | DashboardMenuRequest | / | menu => `DashboardMenu`, "admin" => `Admin` |
| quil.editor.request  | Quil | EQuilEditor | `addScripts(array $paths)`, `retrieveScripts(): array` | EQuilEditor |
| theming.pages.get | Theming | EGetThemePages | `addPages(array $pages)` | array of `ThemePage` |
| theme.register | Theming | EThemeRegister | `addTheme(ThemeAPI $themeAPI, int $packageID)` | theme => `ThemeAPI`, packageID |

---

## Summary

The AWT Event System provides a **lightweight**, and **asynchronous-like** event bus.  
It ensures reliable communication between packages without introducing dependency coupling.