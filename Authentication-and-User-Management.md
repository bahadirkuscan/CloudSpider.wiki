# Authentication and User Management


This page documents CloudSpider's authentication system, user role model, login flow, admin panel operations, snapshot sharing, and security considerations.


---


## 1. Overview


CloudSpider uses a multi-layered authentication and authorization system:


| Component | Technology | Purpose |
|---|---|---|
| **Session management** | Flask-Login | Manages login/logout, session cookies, `@login_required` decorator |
| **User database** | SQLite | Stores user accounts and snapshot metadata |
| **Password hashing** | bcrypt | Secure one-way hashing for user passwords and snapshot share passwords |
| **Role enforcement** | Custom `@role_required` decorator | Restricts API endpoints to specific roles |


**Source files:**
- [app.py](https://github.com/bahadirkuscan/CloudSpider/blob/main/src/gui/app.py) — Flask routes, Flask-Login setup, role decorator
- [db.py](https://github.com/bahadirkuscan/CloudSpider/blob/main/src/gui/db.py) — SQLite schema, user CRUD, password verification


---


## 2. First Run


On first startup, CloudSpider automatically initializes the database and creates a default admin account:


1. The SQLite database is created at the path specified by `CLOUDSPIDER_DB` environment variable (default: `/app/data/cloudspider.db`)
2. The schema is applied (`users`, `snapshots_meta`, `app_state` tables)
3. A check is made against the `app_state` table to determine if this is the first initialization
4. If first run, an `admin` user is created with:
   - **Username:** `admin`
   - **Password:** Randomly generated 16-character string (letters, digits, and `!@#$%&*`)
   - **Role:** `admin`
5. The password is printed to **stdout** and will **not** be shown again


```
============================================================
  CloudSpider — First Run Setup
============================================================
  Default admin credentials:
    Username : admin
    Password : aB3$kL9#mN2pQ5xR

  ⚠  This password will NOT be shown again.
  Change it from the Admin Panel after login.
============================================================
```


> [!WARNING]
> The auto-generated admin password is only displayed once in the container logs. If you lose it, you will need to delete the SQLite database to trigger a fresh initialization. Always change the admin password after first login.


---


## 3. User Roles


CloudSpider enforces three distinct user roles with progressively restricted permissions:


| Capability | `admin` | `full` | `readonly` |
|---|:---:|:---:|:---:|
| View graph | ✅ | ✅ | ✅ |
| Find escalation paths | ✅ | ✅ | ✅ |
| Load own snapshots | ✅ | ✅ | ✅ |
| Load public snapshots | ✅ | ✅ | ✅ |
| View credentials list | ✅ | ✅ | ✅ |
| Get session state | ✅ | ✅ | ✅ |
| Add/remove/activate credentials | ✅ | ✅ | ❌ |
| Run discovery pipeline | ✅ | ✅ | ❌ |
| Build/extend graph | ✅ | ✅ | ❌ |
| Execute edge actions | ✅ | ✅ | ❌ |
| Save snapshots | ✅ | ✅ | ❌ |
| Change snapshot visibility | ✅ | ✅ | ❌ |
| Delete own snapshots | ✅ | ✅ | ✅ |
| Clear graph | ✅ | ✅ | ❌ |
| Create users | ✅ | ❌ | ❌ |
| Delete users | ✅ | ❌ | ❌ |
| Change user roles | ✅ | ❌ | ❌ |
| Change own password (Admin Panel) | ✅ | ❌ | ❌ |
| Change own password (⚙️ button) | ✅ | ✅ | ✅ |
| Reset user passwords | ✅ | ❌ | ❌ |


### Role Enforcement


Roles are enforced at the API level using a `@role_required` decorator:


```python
@app.route("/api/pipeline/discover", methods=["POST"])
@role_required("admin", "full")
def run_discovery():
    ...
```


The decorator is layered on top of `@login_required` — it first checks authentication, then verifies the user's role is in the allowed set. A `403 Insufficient permissions` error is returned for unauthorized roles.


### Role Constraints


- New users can only be created with the `full` or `readonly` role (not `admin`)
- The admin's role cannot be changed
- The admin account cannot be deleted


---


## 4. Login Flow


```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Flask as Flask Server
    participant DB as SQLite

    User->>Browser: Navigate to /
    Browser->>Flask: GET /
    Flask-->>Browser: 302 Redirect → /login
    Browser->>Flask: GET /login
    Flask-->>Browser: login.html
    User->>Browser: Enter credentials
    Browser->>Flask: POST /api/auth/login<br/>{username, password}
    Flask->>DB: get_user(username)
    DB-->>Flask: user record
    Flask->>Flask: bcrypt.checkpw(password, hash)
    alt Credentials valid
        Flask->>Flask: login_user(user, remember=True)
        Flask-->>Browser: 200 {status: "ok", username, role}
        Browser->>Flask: GET /
        Flask-->>Browser: index.html (SPA)
    else Invalid credentials
        Flask-->>Browser: 401 {error: "Invalid username or password."}
    end
```


### Details


1. **Unauthenticated requests** to protected pages are redirected to `/login`
2. **API requests** without authentication return `401 Authentication required`
3. The login POST sends credentials as JSON to `/api/auth/login`
4. On success, Flask-Login creates a session cookie with `remember=True` and `session.permanent = True`
5. The client is returned the username and role for UI customization
6. **Logout** via `POST /api/auth/logout` clears the session


### Session Identity


The `GET /api/auth/me` endpoint returns the current user's identity:


```json
{
  "username": "alice",
  "role": "full"
}
```


This is used by the frontend on page load to restore the user context and customize the UI based on role.


---


## 5. Admin Panel


The Admin Panel is available only to users with the `admin` role. It provides the following operations:


### 5.1 Create Users


```
POST /api/admin/users
Body: { "username": "bob", "password": "secret123", "role": "full" }
```


- Username must be non-empty and unique (case-insensitive via `COLLATE NOCASE`)
- Password must be at least 4 characters
- Role must be `full` or `readonly`
- The `created_by` field is set to the admin's username


### 5.2 Delete Users


```
DELETE /api/admin/users/<username>
```


When a user is deleted, the following cleanup occurs:


1. All of the user's snapshots are deleted from disk
2. All snapshot metadata records are removed from SQLite
3. The user's Neo4j graph data is cleared (`DETACH DELETE` with `_owner` filter)
4. The user's in-memory Orchestrator instance is removed
5. The user record is deleted from SQLite


> [!IMPORTANT]
> The admin account cannot be deleted. Attempting to do so returns a `400` error.


### 5.3 Change User Roles


```
PUT /api/admin/users/<username>/role
Body: { "role": "readonly" }
```


- Only `full` ↔ `readonly` changes are allowed
- The admin's own role cannot be changed


### 5.4 Change Admin Password


```
PUT /api/admin/password
Body: { "current_password": "old_pw", "new_password": "new_pw" }
```


- Requires the current password for verification
- New password must be at least 4 characters
- The password hash is updated in-place using bcrypt


### 5.5 Reset User Password


```
PUT /api/admin/users/<username>/password
Body: { "new_password": "new_pw" }
```


- Admin can reset any non-admin user's password **without knowing the current password**
- The admin's own password cannot be reset through this endpoint (they must use section 5.4 which requires current password verification)
- New password must be at least 4 characters
- A 🔑 button is available next to each user in the Admin Panel user list


---


## 6. Snapshot Sharing


Snapshots have two visibility modes that control access by other users:


### Private (Default)


- Only the snapshot owner can load it
- Admin users can also load private snapshots
- No password required


### Public


- Any authenticated user can load the snapshot
- A **share password** must be set when making a snapshot public
- The share password is hashed with bcrypt and stored in the `snapshots_meta` table
- Other users must provide the correct password to load the snapshot
- Read-only users can load public snapshots (but cannot create or modify them)


### Changing Visibility


```
POST /api/snapshots/<name>/visibility
Body: { "visibility": "public", "password": "share_secret" }
```


- Only the snapshot owner (or admin) can change visibility
- A password is **required** when setting visibility to `public`
- Setting visibility back to `private` clears the password hash


### Access Matrix


| Scenario | Owner | Admin | Other (`full`) | Other (`readonly`) |
|---|:---:|:---:|:---:|:---:|
| Load private snapshot | ✅ | ✅ | ❌ | ❌ |
| Load public snapshot (with password) | ✅ | ✅ | ✅ | ✅ |
| Delete snapshot | ✅ | ✅ | ❌ | ❌ |
| Change visibility | ✅ | ✅ | ❌ | ❌ |


---


## 7. Security Notes


### Credential Storage


- AWS credentials (access keys, secret keys, session tokens) are stored **in-memory only** within the per-user `Orchestrator` instance
- Credentials are **never written to disk** in plaintext — the only persistence path is through encrypted snapshots (PBKDF2 + Fernet)
- When a user logs out or the server restarts, in-memory credentials are lost (unless saved to a snapshot)


### Password Security


- All user passwords are hashed with **bcrypt** (salt is automatically generated per hash)
- Snapshot share passwords also use bcrypt
- The auto-generated admin password uses Python's `secrets` module for cryptographically secure random generation


### Flask Secret Key


The `FLASK_SECRET_KEY` environment variable serves two critical purposes:


1. **Session cookie signing** — Flask uses it to sign session cookies (tampering protection)
2. **Snapshot encryption** — it is the input to the PBKDF2 key derivation for Fernet snapshot encryption


> [!CAUTION]
> For production deployments, **always** set a strong, persistent `FLASK_SECRET_KEY` environment variable. If the key changes, existing session cookies will be invalidated and **all existing encrypted snapshots will become unreadable**.


If not set, Flask will generate a random key on each startup, which means:
- Sessions will not persist across server restarts
- Snapshots saved under one key cannot be loaded after a restart with a different key


### Session Isolation


- Each user has their own `Orchestrator` instance with isolated credential store, pipeline state, and Neo4j graph scope
- Neo4j data isolation is enforced at the query level via the `_owner` property on all nodes
- Session state (node positions, edge statuses, compromised nodes) is stored per-user in server memory


### Database Configuration


The SQLite database uses:
- **WAL journal mode** — enables concurrent reads during writes
- **Foreign keys enabled** — ensures referential integrity (e.g., cascading snapshot deletion when a user is deleted)
- **NOCASE collation** on usernames — prevents `admin` / `Admin` / `ADMIN` duplicates


---


## 8. Self-Service Password Change


All authenticated users (regardless of role) can change their own password via the ⚙️ button in the header, next to the Logout button.


```
PUT /api/auth/password
Body: { "current_password": "old_pw", "new_password": "new_pw" }
```


### Flow


1. User clicks the ⚙️ button in the header bar
2. A modal opens with three fields: Current Password, New Password, Confirm New Password
3. The frontend validates that the new passwords match before submitting
4. The backend verifies the current password using bcrypt
5. If correct, the password hash is updated in-place
6. The modal closes and a success toast is shown


### Security Notes


- The current password is **always required** for self-service changes (unlike admin resets)
- The new password must be at least 4 characters
- This endpoint is available to **all roles**: `admin`, `full`, and `readonly`
- Admin users can also change their password from the Admin Panel (section 5.4), which provides an equivalent flow
