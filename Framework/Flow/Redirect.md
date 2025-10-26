# Redirect System

The **Redirect System** in AWT provides a simple and unified API for managing page redirections, including returning to the previous page and routing to named destinations.  
It is composed of two core classes:

1. **Redirect** - handles redirection logic and route mapping.  
2. **BreadCrumbs** - tracks and stores the last visited page within the user session.

---

## Overview

| Component | Responsibility |
|------------|----------------|
| `Redirect` | Handles redirection actions (to a route, previous page, or custom URL). |
| `BreadCrumbs` | Manages session-based tracking of the last visited page. |

Both classes extend the AWT **SessionHandler**, ensuring consistent session state and secure storage of navigation data.

---

## Class: BreadCrumbs

> **Namespace:** `redirect\\breadcrumbs`  
> **Extends:** `session\\SessionHandler`

### Purpose

`BreadCrumbs` maintains session-based navigation history by storing the last visited page URL.  
This class is essential for implementing “Back” navigation within AWT.

---

### Properties

```php
private string $last;
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `__construct()` |  | Initializes the breadcrumb tracker, loading the last visited page from the session or setting the current request as the first record. |
| `setLast(): void` | `void` | Updates the session’s `last_page` value to the current page URL. |
| `getLast(): string` | `string` | Returns the URL of the last visited page. |

---

### Example

```php
use redirect\\breadcrumbs\\BreadCrumbs;

$crumbs = new BreadCrumbs();

// Store current page as last visited
$crumbs->setLast();

// Retrieve last visited page
$previous = $crumbs->getLast();
```

---

## Class: Redirect

> **Namespace:** `redirect`  
> **Extends:** `redirect\\breadcrumbs\\BreadCrumbs`

### Purpose

`Redirect` provides flexible routing and navigation control.  
It allows developers to redirect users to predefined routes, custom URLs, or the last visited page - all while leveraging the session-based breadcrumb system.

---

### Properties

```php
public array $routes = [];
public string $redirectTo;
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `__construct()` |  | Initializes the redirect system and breadcrumb tracking. |
| `setRoutes(array $routes): void` | `void` | Defines an associative array of named routes for redirection. |
| `route(string $name): self` | `self` | Sets `$redirectTo` to the URL of a named route. |
| `back(): self` | `self` | Redirects to the last visited page using breadcrumbs. |
| `redirect(string $path): self` | `self` | Manually sets a redirection target to a custom URL or path. |
| `getRedirectTo(): string` | `string` | Returns the current target redirection URL. |

---

### Example

```php
use redirect\\Redirect;

$redirect = new Redirect();

// Define route mappings
$redirect->setRoutes([
    'home' => '/index',
    'dashboard' => '/admin/dashboard',
    'logout' => '/auth/logout'
]);

// Redirect to a named route
$redirect->route('dashboard');

echo $redirect->getRedirectTo(); // Output: /admin/dashboard

// Redirect back to previous page
$redirect->back();

echo $redirect->getRedirectTo(); // Output: last visited URL

// Manually redirect to specific URL
$redirect->redirect('/custom/path');
```

---

## Integration with SessionHandler

Both **Redirect** and **BreadCrumbs** extend the core `SessionHandler`, ensuring that navigation history and redirect targets are preserved across user sessions.  
This makes AWT’s redirect mechanism both **stateful** and **session-aware**, allowing seamless user flow throughout the application.

---

## Summary

The **Redirect System** in AWT simplifies navigation management by providing built-in support for:

- Session-based navigation history tracking  
- Named route mapping  
- Backward navigation to previous pages  
- Manual and programmatic redirects  

By combining **Redirect** with **BreadCrumbs**, developers can easily control user flow while preserving consistent session context across the AWT runtime.