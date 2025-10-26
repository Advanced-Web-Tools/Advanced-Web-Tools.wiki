# Architecture

The **Advanced Web Tools (AWT)** CMS is entirely built from scratch on top of the **AWT Framework**, designed for deterministic, event-driven, and non-blocking execution.

Its design philosophy is simple yet powerful:
> **Use only what is needed. Share what is created.**

This principle is implemented through a **modular hybrid architecture**, where each **runtime package** operates as an independent execution context with its own controlled life-cycle.

> For technical details, see [Runtime](./Runtime/).

---

## Core Principles

The AWT Framework functions as a **micro-kernel** - the immutable foundation that provides all essential system capabilities.  
It guarantees stability and deterministic runtime execution, while higher-level functionality is introduced through dynamically loadable runtime packages.

### Core Components
Core represents the static layer of the system. It is always active and cannot be replaced or extended at runtime.  
It includes:
- **Runtime** - manages event dispatching, package linking, and deterministic scheduling.  
- **Database** - lightweight data abstraction.  
- **Router and Dispatcher** - deterministic URL routing system with zero re-evaluation overhead.  
- **Controllers & Models** - core MVC abstraction.  
- **View, Renderer** - dynamic DOM renderer optimized for high-frequency updates.  
- **Session, Config** - internal service classes ensuring consistent global state.
- **Many more**

### Runtime Packages
Runtime represents the dynamic, extendable layer.  
Each **package** is mounted at runtime and follows a strict event-based life-cycle:
1. **Initialization** - package is registered and verified.  
2. **Event Binding** - package subscribes to kernel events.  
3. **Execution** - package runs in isolated context, sharing only immutable dependencies.  

---

## Framework Structure

The AWT Framework is logically split into two domains:

| Domain | Description |
|---------|-------------|
| **Core** | Contains immutable system components such as `Runtime`, `Database`, `DataManager`, `Router`, `Model`, `Controller`, and `View`. These classes define the base execution environment and never change during runtime. |
| **Runtime** | Contains all user-facing and extendable modules - referred to as **packages**. These operate through the runtime kernel, executing within an event-driven sandbox environment that ensures thread-safe, deadlock-free operations. |

---

## Project Structure

```asci
└── Advanced Web Tools/
    ├── dev_run/               # Development server
    ├── awt_src/               # Core framework source
    │   ├── vendor/            # External dependencies (BladeOne)
    │   ├── jobs/              # Task and job definitions
    │   │   └── loaders/       # Autoloader
    │   ├── functions/         # Global helper functions
    │   └── classes/           # Core system classes
    ├── awt_data/              # Persistent data storage
    │   ├── temp/              # Temporary runtime data
    │   └── media/             # Media storage
    │       ├── icons/
    │       └── uploads/
    │           ├── video/
    │           ├── other/
    │           ├── image/
    │           ├── document/
    │           └── audio/
    └── awt_packages/          # Installed runtime packages
```

---

### Summary

AWT’s architecture is a **hybrid between a micro-kernel and a runtime-extensible framework**.  
The core remains immutable, ensuring absolute stability, while the runtime layer provides complete flexibility.  
This design allows AWT CMS to maintain **high performance (sub-second response times)** even when multiple runtime packages, database operations, and event handlers are active simultaneously.
> See [Proof of concept](./Proof-of-concept)
