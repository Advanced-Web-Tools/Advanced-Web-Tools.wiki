# Welcome to the AWT Wiki

**Advanced Web Tools (AWT)** is a high-performance hybrid PHP framework and CMS designed for runtime extensibility, deterministic execution, and modular architecture.

The **AWT CMS** is powered by the **AWT Framework** — a custom, from-scratch foundation built for *non-blocking*, event-driven performance, exceptional scalability, and runtime flexibility.

---

## AWT as a Micro-Kernel

The **AWT Framework** functions as a micro-kernel system.  
All functionality beyond the immutable core components (such as the renderer, router, session handler, and data manager) is implemented through *runtime packages*.

Each package follows a custom **runtime life cycle** that ensures deterministic behavior while maintaining high flexibility.  
This hybrid architecture enables AWT to consistently achieve **95–100 Lighthouse performance scores**, even when running multiple packages simultaneously — including complex dynamic pages, DOM injections, database queries, and runtime event operations.

See [proof of concept](./Proof-of-concept/)

---

## For Developers  
### Learn About the AWT Framework
Explore the core architecture, package management system, runtime model, and event-driven execution principles that power AWT.

- [Architecture](./Architecture)
- [Packages](./Packages)
- [Runtime](./Runtime)
- [Inter-Runtime Communication](./Inter-runtime-communication)
- [Cross-Runtime Communication](./Cross-runtime-communication)
- [Event System](./Event-System)
- [Routers](./Router)
- [Controllers](./Controllers)
- [Databases and Models](./Databases-and-Models)
- [Table Management](./Table-Management)
- [Post-Installation Hooks]()
- [Post-Update Hooks]()
- [Data Handling]()
- [Core Components]()

---

## For Users  
### Learn How to Use the AWT CMS
Discover how to build, configure, and extend your website using the integrated CMS layer built on top of the AWT Framework.
