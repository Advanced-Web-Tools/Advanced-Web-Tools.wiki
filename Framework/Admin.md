# Admin System

The **Admin System** provides authentication, session management, and role-based access control for AWT administrators.  
It is composed of three primary components:

1. **AdminModel** - represents an administrator entity and manages credentials, permissions, and profile data.  
2. **AdminAuthentication** - handles login verification and session initialization.  
3. **Admin** - provides a simplified interface for permission checks and session validation.

---

## Overview

| Component | Responsibility |
|------------|----------------|
| `AdminModel` | Core administrative model used to represent and manipulate admin users. |
| `AdminAuthentication` | Verifies credentials and initializes authenticated sessions. |
| `Admin` | Provides role-based permission validation and logout functionality. |

All administrator information is stored in the **`awt_admin`** table and automatically loaded into the model upon authentication.

---

## Class: AdminModel

> **Namespace:** `admin\\model`  
> **Extends:** `model\\Model`  
> **Depends on:** `session\\SessionHandler`

### Purpose

`AdminModel` provides a complete representation of an administrator, including their role, credentials, and profile information.  
It is responsible for data retrieval, credential hashing, and user registration.

---

### Properties

```php
public ?int $id = null;
public ?string $username;
public ?string $profile_picture;
public ?int $permission_level;
public ?string $token = null;

public ?string $firstname;
public ?string $lastname;
public ?string $email;
public ?string $role;
public ?string $password;

private SessionHandler $session;

private array $roles = [
    "Admin",
    "Moderator",
    "Author",
];
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `__construct(?int $id = null, bool $manual = false)` |  | Loads an admin record by ID or initializes it from the current session. |
| `setID(int $id): self` | `self` | Sets the admin ID and internal model reference. |
| `setUsername(string $username): self` | `self` | Defines administrator username. |
| `setProfilePicture(?string $profile_picture): self` | `self` | Assigns or updates the profile picture. |
| `setPermLevel(int $permission_level): self` | `self` | Sets permission level and automatically adjusts role. |
| `setPassword(string $password): self` | `self` | Hashes and sets the password using SHA-512. |
| `setEmail(string $email): self` | `self` | Assigns the administrator’s email address. |
| `setFirstname(string $firstname): self` | `self` | Sets the first name. |
| `setLastname(string $lastname): self` | `self` | Sets the last name. |
| `setRole(): self` | `self` | Maps permission level to a role string (Admin/Moderator/Author). |
| `setToken(string $token): self` | `self` | Stores the authentication token. |
| `createToken(): self` | `self` | Generates a unique authentication token for session validation. |
| `changePassword(string $oldPassword, string $newPassword): bool` | `bool` | Verifies old password and updates with a new one if valid. |
| `register(): int|bool` | `int|bool` | Saves the admin record into `awt_admin` table; returns new ID or false. |

---

## Class: AdminAuthentication

> **Namespace:** `admin`  
> **Extends:** `session\\SessionHandler`  
> **Depends on:** `database\\DatabaseManager`

### Purpose

`AdminAuthentication` manages the **login process** by verifying user credentials against the `awt_admin` table and initializing an active admin session.  
It extends `SessionHandler` to use AWT’s custom session management system.

---

### Properties

```php
private string $userName;
private string $password;
private DatabaseManager $database;
```

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `__construct(string $userName, string $password)` |  | Initializes authentication with given credentials. |
| `authenticate(): bool` | `bool` | Verifies the username and password, then creates an authenticated session if valid. |

---

### Authentication Process

1. Password is hashed using **SHA-512**.  
2. The system queries the `awt_admin` table for matching credentials.  
3. If a record is found:
   - The session is initialized.  
   - `$_SESSION['admin']` is populated with user data (ID, username, permission level, token).  
   - The user’s last login IP is updated in the database.  
4. The method returns **`true`** if successful, **`false`** otherwise.

---

## Class: Admin

> **Namespace:** `admin`  
> **Extends:** `admin\\model\\AdminModel`

### Purpose

`Admin` acts as a higher-level API for authenticated administrative actions.  
It handles permission validation, authentication state checks, and logout operations.

---

### Methods

| Method | Return | Description |
|---------|---------|-------------|
| `__construct()` |  | Loads the current authenticated administrator. |
| `checkPermission(int $level): bool` | `bool` | Verifies if current admin’s permission level is equal to or higher than the specified level. |
| `checkAuthentication(): bool` | `bool` | Confirms if the admin is logged in and the session token matches. |
| `logout(): void` | `void` | Logs out the current admin by clearing session data. |

---

### Example

```php
use admin\AdminAuthentication;
use admin\Admin;

// Authenticate admin
$auth = new AdminAuthentication("superuser", "secret123");

if ($auth->authenticate()) {
    $admin = new Admin();

    if ($admin->checkPermission(1)) {
        echo "Access granted.";
    }

    if ($admin->checkAuthentication()) {
        echo "User is authenticated.";
    }

    // Logout when done
    $admin->logout();
}
```

---

## Roles and Permissions

| Level | Role | Description |
|--------|------|-------------|
| 0 | **Admin** | Full access to all administrative and system-level operations. |
| 1 | **Moderator** | Limited access to content and package management. |
| 2 | **Author** | Can create or edit content but cannot manage system-level resources. |

---

## Summary

The **Admin System** provides secure and structured management of administrator users.  
By combining the **AdminModel**, **AdminAuthentication**, and **Admin** classes, AWT ensures:

- Centralized and secure authentication  
- Role-based access control  
- Seamless session integration  
- Easy credential and profile management