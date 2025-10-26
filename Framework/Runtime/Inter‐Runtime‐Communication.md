# Inter-Runtime-Communication

The **Inter-Runtime Communication System** provides a structured and deterministic mechanism for **communication between multiple runtime instances** within the same package.  
This design enables modular runtimes to share state, invoke methods, and access each other’s controllers, routes, and data layers without direct coupling.

---

## Overview

Each runtime in AWT operates as an **isolated execution unit**, but through controlled linkage via the `RuntimeLinkerAPI`, runtimes within the same package can interact safely and efficiently.

This model allows:
- Controlled access between runtime instances.
- Shared object communication via **passable** references.
- Runtime linking of controllers, routers, and other components.  

---

## Communication Flow

```
Package → Runtime A → Runtime B → Runtime C → ...
```

Runtime A acts as the **linking runtime** that coordinates communication between all other runtimes.  
To enable this capability, Runtime A must extend the `RuntimeLinkerAPI` and configure the necessary **runtime flags**.

---

## Runtime Setup

### Example: DashboardRuntime

> **Class:** `DashboardRuntime`  
> **Extends:** `RuntimeLinkerAPI`

```php
final class DashboardRuntime extends RuntimeLinkerAPI
{    
    final public function environmentSetup(): void
    {
        parent::environmentSetup();
        $this->setRuntimeFlag(ERuntimeFlags::CreatePassableObject);
        $this->setRuntimeFlag(ERuntimeFlags::AccessOtherInstances);
    }
}
```

Here, two important runtime flags are configured:

| Flag | Description |
|------|--------------|
| `ERuntimeFlags::CreatePassableObject` | Enables the runtime to create objects that can be shared across linked runtimes. |
| `ERuntimeFlags::AccessOtherInstances` | Allows access to other runtime instances within the same package. |

---

## Linking Other Runtimes

Within the `main()` method, the `createLink()` function is used to establish connections between related runtimes.

```php
final public function main(): void
{
    $this->createLink("DashboardController", "/controllers/DashboardController.php");
    $this->createLink("DashboardRoutes", "/routes/DashboardRoutes.php");
}
```

The **RuntimeHandler** automatically performs the following steps:

1. Copies the `DashboardRuntime` instance into the `passable` array.  
2. Creates runtime instances of `DashboardController.php` and `DashboardRoutes.php`.  
3. Registers all newly created runtimes as passable objects, enabling cross-runtime access.  

Each linked runtime may again set flags such as `ERuntimeFlags::AccessOtherInstances` to enable **bidirectional communication**.

### Read carefully!
> **NOTE:** The execution and creation order of "sub-runtimes" is determined by the order of calls that were made using `createLink()` method!<br>
> This means that:
> - `RuntimeRouterAPI` can only access runtimes that were executed before itself!
> - The linking order defines the dependency hierarchy, ensuring deterministic execution flow.
> - Late-linked runtimes cannot access earlier instances unless they are explicitly declared as passable objects.

---

## Accessing Linked Runtimes

After linking, runtimes can reference each other via the `getPassable()` method.  
This allows shared access to controllers, routers, and services defined elsewhere in the same package.

### Example: DashboardRoutes

> **Class:** `DashboardRoutes`  
> **Extends:** `RuntimeRouterAPI`

```php
final class DashboardRoutes extends RuntimeRouterAPI
{
    private RuntimeControllerAPI $controller;

    public function setup(): void
    {
        $this->controller = $this->getPassable("Dashboard", "DashboardController");
    }

    public function main(): void
    {
        // Views
        $this->addRouter(new Router("/dashboard", "index", $this->controller->getController("DashboardController")));
        $this->addRouter(new Router("/dashboard/login/{status}", "login", $this->controller->getController("DashboardController")));

        // Actions
        $this->addRouter(new Router("/dashboard/loginAction", "loginAction", $this->controller->getController("ActionController"), true));
        $this->addRouter(new Router("/dashboard/logout", "logoutAction", $this->controller->getController("ActionController"), true));
    }
}
```

### Explanation

- `getPassable("Dashboard", "DashboardController")` retrieves a shared runtime instance of the `DashboardController`.  
- The runtime then uses this instance to bind routes and actions.  
- Both `DashboardRoutes` and `DashboardController` can access shared state or methods via passable references.  
- This ensures **low coupling** while maintaining **direct, controlled runtime access**.

---

## Runtime Communication Rules

| Rule | Description |
|------|--------------|
| Passable Objects | Any runtime flagged with `CreatePassableObject` is added to the `passable` pool. |
| Access Scope | Only runtimes flagged with `AccessOtherInstances` can read or invoke other runtimes. |
| Determinism | All communication follows a linear, deterministic sequence during runtime setup. |

---

## Benefits

- Enables **modular runtime cooperation** within packages.  
- Reduces dependency complexity through **shared runtime interfaces**.  
- Package can be separated into smaller micro-service, improving stability and readability.
- Improves **runtime execution performance** via direct memory linking rather than I/O communication.

---

## Summary

The **Inter-Runtime Communication** layer in AWT provides a **safe, structured, and deterministic communication system** for all runtime instances inside a package.  
By leveraging `RuntimeLinkerAPI` and runtime flags, developers can build advanced multi-runtime packages capable of synchronized execution, data sharing, and modular extensibility.

