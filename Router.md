# Routing System

The **AWT Routing System** is an integral part of the framework.  
It provides modular routing that connects **user requests** to the appropriate **controllers** and **views** within runtime packages.

---

## Overview

The AWT Router operates as part of the **RuntimeRouterAPI** layer but can also work independently, enabling each runtime or package to define its own routing context.  

---

## Router Class

> **Class:** `Router`  
> **Namespace:** `router`  
> **Implements:** `IRouter`

### Description

The `Router` class represents a single route definition within the AWT system.  
It defines how incoming HTTP requests are matched and processed by specific controllers.

### Example

```php
$router = new Router("/dashboard", "index", new Controller());
```

### Constructor

```php
__construct(string $path, string $action, Controller $controller, bool $service = false)
```

| Parameter | Type | Description |
|------------|------|-------------|
| `path` | `string` | URL path for the route (supports dynamic parameters using curly brackets). |
| `action` | `string` | Target method within the controller. |
| `controller` | `Controller` | Name of the controller handling the request. |
| `service` | `bool` | Doesn't do anything but provides nice way for other developers to separate API's |


### Properties

Property | Type | Description
-- | -- | --
$name | ?string | Optional route name for internal reference.
$path | string | URL path pattern (supports dynamic parameters using {param}).
$action | string | Controller method to be executed when the route matches.
$alias | ?string | Alternative name for the route.
$controller | Controller | Controller instance responsible for handling the route.
$eventDispatcher | EventDispatcher | Event dispatcher instance used for route events such as RouteEnterEvent.
$shared | array | Shared objects available to the route.
$service | bool | Indicates whether the route performs background or data-processing tasks (hidden from UI).


### Methods
Method | Return Type | Description
-- | -- | --
__construct(string $path, string $action, Controller $controller, bool $service = false) | self | Initializes a new route with path, action, and controller.
setName(string $name) | self | Sets a human-readable name for the route (chainable).
setAlias(string $alias) | self | Assigns an alias for easier route referencing.
addEventDispatcher(EventDispatcher $eventDispatcher) | self | Registers an event dispatcher for this route instance.
match(string $requestPath) | ?array | Compares the request path with the route pattern and returns matched parameters, or null if no match.
route(array $params = []) | View \| Redirect | Executes the matched controller action and dispatches a RouteEnterEvent.

---

## RouterManager Class

> **Class:** `RouterManager`  
> **Namespace:** `router\manager`

### Description

`RouterManager` serves as the central routing registry for a framework.  
It holds all routes registered by all runtimes and executes resolution logic when a request is received.


### Properties
Property | Type | Description
-- | -- | --
$routesName | array | Stores all registered routes, indexed by their names.
$routesPath | array | Stores routes indexed by their URL paths for quick lookup.
$currentPath | string | The current request path extracted from $_SERVER['REQUEST_URI'].
$eventDispatcher | EventDispatcher | The event dispatcher handling routing-related events such as RouteEnterEvent.

### Methods 

Method | Return Type | Description
-- | -- | --
__construct() | void | Initializes the router manager and captures the current request URI path.
addRouter(Router $route) | void | Registers a new route instance. If no name is set, assigns one automatically.
loadRouters(array $routers) | void | Bulk-loads multiple router instances at once.
getRoutes() | array | Returns all registered routes, indexed by their names.
getRouteByName(string $name) | ?Router | Retrieves a specific route by its name.
getRouteByPath(string $path) | ?Router | Retrieves a specific route by its URL path.
startRouter() | View \| Redirect | Starts the routing process — matches the current path and executes the corresponding controller action.
handleNotFound() | void | Outputs a 404 response if no routes match the current request.


### Responsibilities

- Manage route registration.  
- Match incoming requests against registered routes.  
- Trigger events (`RouteEnterEvent`) when a route is accessed.  
- Handle **dynamic route listeners** through `EDynamicRouteListener`.  
- Integrate seamlessly with **RuntimeRouterAPI**.

### Example

```php
$routerManager = new RouterManager();
$routerManager->addRouter(new Router("/dashboard", "index", DashboardController));
$routerManager->addRouter(new Router("/dashboard/loginAction", "loginAction", ActionController, true));
```

---

## Interface: IRouter

> **Interface:** `IRouter`  
> **Purpose:** Defines the contract for all routing objects.

### Methods

| Method |
|--------|
| `public function addRouter(Router $router): void` |
| `public function getRouters(): array` |

This ensures all router implementations remain consistent across runtimes.

---

## Events and Dynamic Routes

AWT Routing uses events. This enables packages to detect when user enters a route and get all the data for that specific route.

### RouteEnterEvent

> **Class:** `RouteEnterEvent`  
> **Namespace:** `router\events`

Triggered when a route is entered or matched.  
Allows packages to react, modify context, or trigger operations.
To use it create listener for "router.enter" event, you can use `IEventListener`. To retrieve data call `bundle()` from the event itself.

---

### EDynamicRoute and EDynamicRouteListener

> **Class:** `EDynamicRouteListener`

Here we are actually using reverse operation. We dispatch framework listens.

| Method | Description |
|-------|--------|
| addRoute(Router $router): void | Pass a router so that listener can dynamically register new Router. |


```php
        $dynamicRoute = new EDynamicRoute();

        foreach ($themeAPI->routes as $route) {
            $dynamicRoute->addRoute($route);
        }

        $this->eventDispatcher->dispatch($dynamicRoute);
```

Listeners `EDynamicRouteListener` enables framework to respond to newly added routes.

---

## Runtime Integration

Routing is an integral part of `RuntimeRouterAPI`.  
Each runtime that extends it can define custom routes during initialization.

### Example

```php
final class DashboardRoutes extends RuntimeRouterAPI {
    private RuntimeControllerAPI $controller;

    public function setup(): void {
        $this->controller = $this->getPassable("Dashboard", "DashboardController");
    }

    public function main(): void {
        $this->addRouter(new Router("/dashboard", "index", $this->controller->getController("DashboardController")));
        $this->addRouter(new Router("/dashboard/login/{status}", "login", $this->controller->getController("DashboardController")));
        $this->addRouter(new Router("/dashboard/logout", "logoutAction", $this->controller->getController("ActionController"), true));
    }
}
```

Each runtime can therefore manage its own routes independently while still participating in shared controller access or event-driven communication.

> **NOTE**: Paths can be overridden!

---

## Summary

AWT’s Routing System is designed to be **modular**, **runtime-aware**, and **event-driven**.  

### Key Features
- Dynamic route management through listeners and events.  
- Event-based route lifecycle (`RouteEnterEvent`, `EDynamicRoute`).  
- Full integration with AWT Runtime APIs.

