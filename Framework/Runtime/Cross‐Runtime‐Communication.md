# Cross-Runtime-Communication

The **Cross-Runtime-Communication System** provides a controlled mechanism that allows **runtimes from different packages** to share or access **specific properties and objects**.  
While this can technically enable limited runtime sharing, its primary goal is to facilitate **object and property exchange** between independent runtime packages, and avoid recreation of objects that can be reused.

---

## Overview

Cross-runtime communication can occur through two main methods:

1. **Event System** - Enables broadcast-style communication across packages using the AWT event dispatcher.  
   (See [Event System](./Event-system))
2. **Shared Objects** – Provides direct access to shared data stored in global memory.

Since the **Event System** is already explained in detail, this section focuses on **Shared Objects**.

---

## Shared Objects

Shared objects are stored in a globally accessible variable called `$shared`.  
This global array is created **before any runtime execution begins**, ensuring all runtimes have access to the same shared context.

Each runtime can contribute to this shared state by adding its own data, which can then be accessed by other runtimes - even from different packages.

---

### Adding Shared Objects

Adding a shared object is done through the `addShared()` method within a runtime.

```php
$this->addShared("Admin", (new Admin()));
```

| Parameter | Type | Description |
|------------|------|-------------|
| `key` | `string` | Identifier for the shared object. |
| `value` | `object|mixed` | The object or variable to share globally. |

> **Example:**  
> The `Admin` object is now globally accessible under the runtime namespace where it was declared.

---

### Fetching Shared Objects

Retrieving a shared object is done through the `getShared()` method.  

```php
$this->getShared("Dashboard", "Admin");
```

| Parameter | Type | Description |
|------------|------|-------------|
| `runtime` | `string` | The name of the runtime that shared the object. |
| `key` | `string` | The identifier used when the object was added. |

This fetches the `Admin` object shared by the `Dashboard` runtime.  
It allows one runtime to access another’s shared resources safely.

---

### Accessing the Entire Shared Array

To retrieve the entire `$shared` registry:

```php
$this->shared;
```

This returns an associative array of all currently available shared objects from all runtimes and packages.

---

## Execution and Scope Rules

| Rule | Description |
|------|--------------|
| **Global Availability** | The `$shared` array exists before any runtime execution begins. |
| **Isolation** | Shared objects do not automatically expose internal runtime logic. |
| **Safety** | Runtimes can only access explicitly shared data. |
| **Memory Persistence** | Shared objects persist during the entire session. |

---

## Example Use Case

### Runtime A (from Package A)
```php
final class AdminRuntime extends RuntimeAPI {
    public function main(): void {
        $this->addShared("Admin", (new Admin()));
    }
}
```

### Runtime B (from Package B)
```php
final class DashboardRuntime extends RuntimeAPI {
    public function setup(): void {
        $admin = $this->getShared("AdminRuntime", "Admin");
        die($admin->username);
    }
}
```

This simple pattern allows Runtime B to access data, services, or state from Runtime A **without direct dependency** - ensuring flexibility and modular separation between packages.

---

## Advantages

- **Decoupled communication** - Enables cross-package collaboration without direct references.  
- **Shared memory efficiency** - Avoids redundant object creation.  
- **Runtime flexibility** - Allows independent runtimes to exchange essential state or services.  
- **Scalability** - Encourages multi-package modular design through global context sharing.

---

## Limitations

- Shared objects must be explicitly registered - implicit sharing is not allowed.  
- Cross-runtime communication should not replace event-driven logic for signaling.  
- Overusing shared objects can lead to unwanted coupling if not properly namespaced.  

---

## Summary

The **Cross-Runtime-Communication System** in AWT provides a lightweight, and sage way to exchange data between runtimes from different packages.  
It is an essential component for **hybrid runtime collaboration**, enabling global data access while preserving isolation and modularity.

