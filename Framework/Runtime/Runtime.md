# Runtime

Also referred to as **Package**, the **Runtime** layer is the core communication and execution layer for all dynamically loaded **Packages** in the AWT kernel.

The runtime system enables **modular execution**, **inter-runtime communication**, and **event-driven orchestration** of independent package instances - each isolated yet connected through the AWT micro-kernel.

---

## Runtime Division

The AWT runtime system is composed of several interconnected components:

| Component | Description |
|------------|-------------|
| **`Runtime`** | Base class extending `Package`. Defines minimal properties shared across all runtimes. |
| **`IRuntime`** | Interface that defines the contract and lifecycle for runtime instances. |
| **`RuntimeAPI`** | Abstract base implementing `IRuntime`. Provides configuration, event dispatching, and inter-runtime communication. |
| **`RuntimeLinkerAPI`** | Abstract class extending `RuntimeAPI`, enabling linkage and communication between multiple runtimes within the same package. |
| **`RuntimeRouterAPI`** | Abstract class extending `RuntimeLinkerAPI`. Adds route management and event dispatching to the runtime. |
| **`RuntimeControllerAPI`** | Abstract class extending `RuntimeAPI`. Manages runtime controllers and environment setup for dynamic execution. |
| **`RuntimeHandler`** | Core orchestrator responsible for initializing, configuring, executing, and linking runtime instances. |
| **`ERuntimeFlags` / `ERuntimeExceptions`** | Enums defining runtime behaviors and exception categories. |
| **`RuntimeExceptions`** | Base class for handling fatal runtime errors deterministically. |

---

## Class Overview

### `Runtime`

>**Namespace:** `packages\runtime`  
>**Extends:** `Package`

```php
class Runtime extends Package {
    public string $installedByUsername;
    public function __construct() {
        parent::__construct();
    }
}
```

A minimal extension of the `Package` class, representing a runtime-capable package. It stores metadata such as the installing user and acts as the foundation for runtime-aware classes.

---

### `IRuntime`

>**Namespace:** `packages\runtime\interface`  

Defines the core interface for all runtime-capable components.

#### Methods

| Method | Description |
|--------|--------------|
| `setInfo(Runtime $runtime)` | Sets metadata and environment details for the runtime instance. |
| `environmentSetup(): void` | Prepares environment configuration before execution. |
| `setup(): void` | Performs additional initialization logic after environment setup. |
| `main(): void` | Contains the main execution logic for the runtime instance. |

---

### RuntimeAPI

>**Namespace:** `packages\runtime\api`  
>**Extends:** `Runtime`  
>**Implements:** `IRuntime`

The `RuntimeAPI` is the **foundation** of all runtime-capable packages. It provides mechanisms for configuration, event dispatching, object sharing, flag management, and communication between runtimes.

#### Key Responsibilities
- Defines configuration flags for execution behavior.
- Handles passable object references between runtimes.
- Manages runtime paths and linked resource loading.
- Integrates event dispatching through `EventDispatcher`.

#### Important Methods
| Method | Description |
|--------|--------------|
| `setInfo(Runtime $runtime)` | Copies runtime metadata and path information. |
| `hasFlags(): bool` | Checks if configuration flags are set. |
| `setRuntimeFlag(ERuntimeFlags $flag)` | Adds configuration flags. |
| `getPassable()` | Retrieves instances shared between runtimes. |
| `getLocalObject()` | Dynamically loads and instantiates local objects. |
| `waitForRuntime()` | Registers a runtime dependency. |
| `addShared()` / `getShared()` | Shares and retrieves instances across runtimes. |

---

### RuntimeLinkerAPI

>**Namespace:** `packages\runtime\api`  
>**Extends:** `RuntimeAPI`

Provides linkage between multiple runtime instances within the same package.

| Method | Description |
|--------|--------------|
| `environmentSetup()` | Sets flags for linker and passable object creation. |
| `createLink(string $name, string $pathFromRoot)` | Creates links to external runtime resources. |

---

### RuntimeRouterAPI

>**Namespace:** `packages\runtime\api`  
> **Extends:** `RuntimeAPI`  
> **Implements:** `IRouter`

Responsible for route registration inside the runtime environment.

| Method | Description |
|--------|--------------|
| `environmentSetup()` | Sets runtime flags for routing, passables, and events. |
| `addRouter(Router $router)` | Adds a new router instance. |
| `getRouters()` | Returns all registered routers. |

---

### RuntimeControllerAPI

> **Namespace:** `packages\runtime\api`  
> **Extends:** `RuntimeAPI`

Handles controller registration and runtime execution environment setup.

| Method | Description |
|--------|--------------|
| `environmentSetup()` | Sets flags for controllers and passable objects. |
| `getController(string $name)` | Returns controller by name. |
| `addController(Controller $controller)` | Registers a controller in runtime memory. |

---

### RuntimeHandler

> **Namespace:** `packages\runtime\handler`  
> **Extends:** `RuntimeExceptions`

Coordinates the lifecycle of all runtime instances - from creation to execution.  
It is responsible for managing runtime flags, linked runtimes, and event dispatching.

#### Core Responsibilities
- Creates, initializes, and executes runtime instances.
- Applies `ERuntimeFlags` to determine behavior.
- Handles linked runtimes recursively.
- Manages passable and sharable runtime objects.

#### Key Methods
| Method | Description |
|--------|--------------|
| `runtimeCreator()` | Creates and sets up new runtime instances. |
| `flagHandler()` | Evaluates and applies runtime flags. |
| `execute()` | Runs the runtime’s main logic and linked dependencies. |
| `loadLinked()` | Loads additional linked runtimes recursively. |
| `resetRuntimeHandler()` | Resets internal handler state. |

---

### ERuntimeFlags

Defines operational flags used to modify runtime behavior.

```php
enum ERuntimeFlags {
    case AccessOtherInstances;
    case CreatePassableObject;
    case RuntimeLinker;
    case Controller;
    case Router;
    case EventDispatcher;
    case WaitForPackage;
}
```


| Flag Type | Description |
|----------------|--------------|
| AccessOtherInstances | Enables that specific `Runtime` instance, to access other instances within the same package. |
| CreatePassableObject | Creates a "passable" instance of current runtime, which other runtimes within the same package can access. |
| Controller | Tells `RuntimeHandler` that current runtime provides controllers. |
| Router | Tells `RuntimeHandler` that current runtime provides routers. |
| RuntimeLinker | Tells `RuntimeHandler` that current runtime provides a set of sub-runtimes that were declared using `createLink()` method. **NOTE**: Execution order of sub-runtimes is explicitly set by the order of calls for `createLink()` method! |
| EventDispatcher | Tells `RuntimeHandler` that current runtime is using event system. |
| WaitForPackage | Tells `Loader` that this runtime depends on other `Runtimes`/`Packages` (explicitly waits for a packages that were defined using `waitForRuntime(string $runtime)` |
---

### `ERuntimeExceptions`

Defines standardized exception categories for the AWT runtime system.

```php
enum ERuntimeExceptions {
    case InvalidFlag;
    case CircularError;
    case NotRuntime;
    case MissingRuntimeAPI;
    case LinkerMissingRuntimeAPI;
}
```

---

### `RuntimeExceptions`

Handles deterministic termination of runtime processes in case of configuration or execution errors.  
Each error is associated with an `ERuntimeExceptions` enum value.

| Exception Type | Description |
|----------------|--------------|
| `InvalidFlag` | Raised when an invalid flag is set. |
| `CircularError` | Occurs when packages depend cyclically on each other. |
| `NotRuntime` | Thrown if a non-runtime object is provided. |
| `MissingRuntimeAPI` | Raised when the runtime API cannot be initialized. |
| `LinkerMissingRuntimeAPI` | Triggered when the linker references non-runtime files. |

---

## Summary

The AWT Runtime system forms the **execution backbone** of the framework.  
It enables dynamic loading, controlled lifecycle management, runtime linking, and concurrent event-based operation of packages - achieving deterministic, non-blocking, and modular runtime execution across all system layers.
