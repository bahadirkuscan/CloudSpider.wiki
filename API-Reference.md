# API Reference


Complete REST API and WebSocket documentation for CloudSpider. All API endpoints are served by the Flask application at `http://localhost:5000`.


**Source:** [app.py](https://github.com/bahadirkuscan/CloudSpider/blob/main/src/gui/app.py)


---


## Conventions


- All request bodies are JSON (`Content-Type: application/json`)
- All responses are JSON
- Authentication is managed via Flask session cookies (set after `POST /api/auth/login`)
- Unauthenticated API requests return `401 {"error": "Authentication required."}`
- Insufficient role permissions return `403 {"error": "Insufficient permissions."}`
- The 🔒 icon indicates the endpoint requires authentication
- Role restrictions are noted where applicable


---


## Auth API


Manages user login, logout, and session identity.


### POST /api/auth/login


Authenticate a user and create a session.


| **Auth** | **Roles** |
|---|---|
| None required | Any |


**Request:**


```json
{
  "username": "admin",
  "password": "aB3$kL9#mN2pQ5xR"
}
```


**Response (200):**


```json
{
  "status": "ok",
  "username": "admin",
  "role": "admin"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Missing username or password |
| `401` | Invalid credentials |


---


### POST /api/auth/logout 🔒


End the current session.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Request:** No body required.


**Response (200):**


```json
{
  "status": "ok"
}
```


---


### GET /api/auth/me 🔒


Return the current user's identity and role.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Response (200):**


```json
{
  "username": "alice",
  "role": "full"
}
```


---


### PUT /api/auth/password 🔒


Change the current user's own password. Available to all authenticated users regardless of role.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Request:**


```json
{
  "current_password": "old_password",
  "new_password": "new_secure_password"
}
```


**Response (200):**


```json
{
  "status": "ok"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Missing current or new password, or new password too short (< 4 chars) |
| `403` | Current password is incorrect |


---


## Admin API


User management operations. All endpoints require the `admin` role.


### GET /api/admin/users 🔒


List all registered users.


| **Auth** | **Roles** |
|---|---|
| Required | `admin` |


**Response (200):**


```json
[
  {
    "id": 1,
    "username": "admin",
    "role": "admin",
    "created_at": "2026-05-30T15:00:00Z",
    "created_by": "system"
  },
  {
    "id": 2,
    "username": "alice",
    "role": "full",
    "created_at": "2026-05-30T16:30:00Z",
    "created_by": "admin"
  }
]
```


---


### POST /api/admin/users 🔒


Create a new user account.


| **Auth** | **Roles** |
|---|---|
| Required | `admin` |


**Request:**


```json
{
  "username": "bob",
  "password": "secret123",
  "role": "full"
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `username` | string | Yes | Must be unique (case-insensitive) |
| `password` | string | Yes | Minimum 4 characters |
| `role` | string | No | `full` (default) or `readonly` |


**Response (200):**


```json
{
  "id": 3,
  "username": "bob",
  "role": "full",
  "created_at": "2026-05-30T17:00:00Z",
  "created_by": "admin"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Username already exists, empty username, password too short, or invalid role |


---


### DELETE /api/admin/users/\<username\> 🔒


Delete a user account. Also cleans up the user's snapshots (files + metadata) and Neo4j graph data.


| **Auth** | **Roles** |
|---|---|
| Required | `admin` |


**Response (200):**


```json
{
  "status": "ok"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | User not found, or attempting to delete the admin account |


---


### PUT /api/admin/users/\<username\>/role 🔒


Change a user's role.


| **Auth** | **Roles** |
|---|---|
| Required | `admin` |


**Request:**


```json
{
  "role": "readonly"
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `role` | string | Yes | `full` or `readonly` — cannot change the admin's role |


**Response (200):**


```json
{
  "status": "ok"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Invalid role or attempting to change admin's role |


---


### PUT /api/admin/password 🔒


Change the admin's own password. Requires current password verification.


| **Auth** | **Roles** |
|---|---|
| Required | `admin` |


**Request:**


```json
{
  "current_password": "old_password",
  "new_password": "new_secure_password"
}
```


**Response (200):**


```json
{
  "status": "ok"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Missing current or new password, or new password too short |
| `403` | Current password is incorrect |


---


### PUT /api/admin/users/\<username\>/password 🔒


Reset a user's password. Does not require the user's current password. Cannot be used to change the admin's own password — use `PUT /api/admin/password` for that.


| **Auth** | **Roles** |
|---|---|
| Required | `admin` |


**Request:**


```json
{
  "new_password": "new_secure_password"
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `new_password` | string | Yes | Minimum 4 characters |


**Response (200):**


```json
{
  "status": "ok"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Missing new password, password too short, or attempting to reset admin's own password |
| `404` | User not found |


---


## Credential API


Manages AWS credential profiles. Credentials are stored in-memory only and scoped to the current user's Orchestrator instance.


### GET /api/credentials 🔒


List all credential profiles for the current user. Never exposes secret keys.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Response (200):**


```json
[
  {
    "name": "dev-account",
    "region": "us-east-1",
    "is_active": true,
    "identity": {
      "arn": "arn:aws:iam::123456789012:user/deployer",
      "account": "123456789012",
      "user_id": "AIDA..."
    }
  },
  {
    "name": "staging",
    "region": "eu-west-1",
    "is_active": false
  }
]
```


---


### POST /api/credentials 🔒


Add a new credential profile.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Request:**


```json
{
  "name": "prod-account",
  "access_key_id": "AKIAIOSFODNN7EXAMPLE",
  "secret_access_key": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
  "session_token": "",
  "region": "us-east-1"
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | Yes | Profile display name |
| `access_key_id` | string | Yes | AWS Access Key ID |
| `secret_access_key` | string | Yes | AWS Secret Access Key |
| `session_token` | string | No | Required for temporary credentials (STS) |
| `region` | string | No | Defaults to `us-east-1` |


**Response (200):**


```json
{
  "status": "ok",
  "name": "prod-account"
}
```


---


### DELETE /api/credentials/\<name\> 🔒


Remove a credential profile by name. If the deleted profile was active, it is deactivated.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Response (200):**


```json
{
  "status": "ok"
}
```


---


### POST /api/credentials/\<name\>/activate 🔒


Activate a credential profile and verify it by calling STS `GetCallerIdentity`.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Response (200):**


```json
{
  "status": "ok",
  "identity": {
    "arn": "arn:aws:iam::123456789012:user/deployer",
    "account": "123456789012",
    "user_id": "AIDA..."
  }
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Profile not found or AWS authentication failed |


---


### GET /api/credentials/active 🔒


Get the currently active credential profile.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Response (200) — Active profile exists:**


```json
{
  "active": true,
  "name": "dev-account",
  "region": "us-east-1"
}
```


**Response (200) — No active profile:**


```json
{
  "active": false
}
```


---


## Pipeline API


Controls the CloudSpider discovery and graph-building pipeline. Requires `admin` or `full` role.


### POST /api/pipeline/discover 🔒


Run the Discovery Engine to extract identities and resources from the active AWS account.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Request:** No body required.


**Response (200):**


```json
{
  "status": "ok",
  "identities": 15,
  "resources": 8,
  "identity_names": ["admin-user", "dev-user", "lambda-role", "Developers"],
  "resource_names": ["data-bucket", "my-function", "web-server"]
}
```


**Side effects:**
- Emits `pipeline_status` WebSocket event: `{"stage": "discovered", "message": "Discovery complete."}`


**Errors:**


| Code | Condition |
|---|---|
| `500` | No active credential profile, or AWS API errors |


---


### POST /api/pipeline/build 🔒


Build the Neo4j graph from previously discovered data.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Request:**


```json
{
  "mode": "build"
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `mode` | string | No | `build` (default) — clears existing graph first. `extend` — merges with existing graph. |


**Response (200):**


```json
{
  "status": "ok",
  "nodes": 23,
  "edges": 41
}
```


**Side effects:**
- Emits `pipeline_status` WebSocket event: `{"stage": "graph_built", "message": "Graph build complete."}`


**Errors:**


| Code | Condition |
|---|---|
| `500` | No discovered data, or Neo4j connection failure |


---


### POST /api/pipeline/run-all 🔒


Run the full pipeline (discovery + graph build) in a single call.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Request:**


```json
{
  "mode": "build"
}
```


**Response (200):**


```json
{
  "status": "ok",
  "discovery": {
    "identities": 15,
    "resources": 8,
    "identity_names": ["..."],
    "resource_names": ["..."]
  },
  "build": {
    "nodes": 23,
    "edges": 41
  }
}
```


---


### GET /api/pipeline/status 🔒


Get the current pipeline stage.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Response (200):**


```json
{
  "stage": "graph_built"
}
```


| Stage Value | Meaning |
|---|---|
| `idle` | No pipeline operation has run |
| `discovering` | Discovery is in progress |
| `discovered` | Discovery complete, ready to build |
| `building` | Graph construction in progress |
| `graph_built` | Graph is ready |
| `error` | Last operation failed |


---


## Graph API


Fetch or clear the current user's Neo4j graph.


### GET /api/graph 🔒


Fetch all nodes and edges from the current user's graph, formatted for D3.js visualization.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Response (200):**


```json
{
  "nodes": [
    {
      "id": "arn:aws:iam::123456789012:user/alice",
      "name": "alice",
      "type": "USER"
    },
    {
      "id": "arn:aws:iam::123456789012:role/admin-role",
      "name": "admin-role",
      "type": "ROLE"
    }
  ],
  "links": [
    {
      "source": "arn:aws:iam::123456789012:user/alice",
      "target": "arn:aws:iam::123456789012:role/admin-role",
      "type": "ASSUME_ROLE"
    }
  ]
}
```


---


### DELETE /api/graph 🔒


Clear the current user's graph (removes all nodes and relationships from Neo4j).


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Response (200):**


```json
{
  "status": "ok"
}
```


---


## Pathfinder API


Discover privilege escalation paths between two nodes.


### POST /api/pathfinder/query 🔒


Find all shortest privilege-escalation paths from a start node to a target node using BFS.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Request:**


```json
{
  "start_arn": "arn:aws:iam::123456789012:user/alice",
  "target_arn": "arn:aws:iam::123456789012:role/admin-role"
}
```


| Field | Type | Required |
|---|---|---|
| `start_arn` | string | Yes |
| `target_arn` | string | Yes |


**Response (200):**


```json
{
  "status": "ok",
  "count": 2,
  "paths": [
    [
      {
        "from_arn": "arn:aws:iam::123456789012:user/alice",
        "from_name": "alice",
        "to_arn": "arn:aws:iam::123456789012:role/admin-role",
        "to_name": "admin-role",
        "relationship": "ASSUME_ROLE"
      }
    ],
    [
      {
        "from_arn": "arn:aws:iam::123456789012:user/alice",
        "from_name": "alice",
        "to_arn": "arn:aws:iam::123456789012:group/admins",
        "to_name": "admins",
        "relationship": "AddUserToGroup"
      },
      {
        "from_arn": "arn:aws:iam::123456789012:group/admins",
        "from_name": "admins",
        "to_arn": "arn:aws:iam::123456789012:role/admin-role",
        "to_name": "admin-role",
        "relationship": "AttachRolePolicy"
      }
    ]
  ]
}
```


> [!NOTE]
> The pathfinder returns **all** shortest paths (same hop count). If multiple paths of the same length exist, all of them are returned.


**Errors:**


| Code | Condition |
|---|---|
| `400` | Missing `start_arn` or `target_arn` |
| `500` | Graph data fetch failure |


---


## Action API


Execute real AWS API calls corresponding to graph edges.


### POST /api/action/execute 🔒


Execute the AWS action represented by a graph edge.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Request:**


```json
{
  "edge_type": "ASSUME_ROLE",
  "source_arn": "arn:aws:iam::123456789012:user/alice",
  "target_arn": "arn:aws:iam::123456789012:role/admin-role"
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `edge_type` | string | Yes | One of the 17 supported edge types |
| `source_arn` | string | Yes | ARN of the source node |
| `target_arn` | string | Yes | ARN of the target node |


**Response (200) — Credential access example (ASSUME_ROLE):**


```json
{
  "success": true,
  "action": "sts:AssumeRole",
  "result": {
    "access_key_id": "ASIA...",
    "secret_access_key": "...",
    "session_token": "...",
    "expiration": "2026-05-30T16:00:00+00:00"
  }
}
```


**Response (200) — Policy modification example (PutUserPolicy):**


```json
{
  "success": true,
  "compromises_target": false,
  "action": "iam:PutUserPolicy",
  "result": {
    "message": "Injected admin inline policy onto user 'bob'. The user's effective permissions are now escalated."
  }
}
```


**Response (200) — Structural edge example (MEMBER_OF):**


```json
{
  "success": true,
  "action": "info:MemberOf",
  "result": {
    "message": "User 'alice' is a member of group 'developers' and inherits all of the group's IAM policies. This is a structural relationship — no API call is needed.",
    "user_arn": "arn:aws:iam::123456789012:user/alice",
    "group_arn": "arn:aws:iam::123456789012:group/developers"
  }
}
```


**Supported Edge Types:**


| Edge Type | AWS Action | Category |
|---|---|---|
| `ASSUME_ROLE` | `sts:AssumeRole` | Credential Access |
| `CreateAccessKey` | `iam:CreateAccessKey` | Credential Access |
| `CreateLoginProfile` | `iam:CreateLoginProfile` / `UpdateLoginProfile` | Credential Access |
| `PutUserPolicy` | `iam:PutUserPolicy` | Policy Modification |
| `AttachUserPolicy` | `iam:AttachUserPolicy` | Policy Modification |
| `PutRolePolicy` | `iam:PutRolePolicy` | Policy Modification |
| `AttachRolePolicy` | `iam:AttachRolePolicy` | Policy Modification |
| `UpdateAssumeRolePolicy` | `iam:UpdateAssumeRolePolicy` | Policy Modification |
| `PutGroupPolicy` | `iam:PutGroupPolicy` | Policy Modification |
| `AttachGroupPolicy` | `iam:AttachGroupPolicy` | Policy Modification |
| `AddUserToGroup` | `iam:AddUserToGroup` | Policy Modification |
| `CreatePolicyVersion` | `iam:CreatePolicyVersion` | Policy Modification |
| `PASS_ROLE` | `iam:PassRole` | Service-Based |
| `CanUpdateFunction` | `lambda:UpdateFunctionCode` + Invoke | Service-Based |
| `CanInvokeFunction` | `lambda:InvokeFunction` | Service-Based |
| `CanRunInstance` | `ec2:RunInstances` | Service-Based |
| `MEMBER_OF` | Structural (informational) | Structural |
| `USES_ROLE` | Structural (informational) | Structural |
| `HAS_ACCESS` | `s3:ListObjectsV2` / `rds:DescribeDBInstances` | Data Access |


**Errors:**


| Code | Condition |
|---|---|
| `400` | Missing required fields |
| `500` | AWS API call failed, or unknown edge type |


---


## Snapshot API


Manage encrypted graph snapshots. Snapshots persist graph data, credentials, and full UI state.


### GET /api/snapshots 🔒


List the current user's own snapshots and public snapshots from other users.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Response (200):**


```json
{
  "own": [
    {
      "id": 1,
      "name": "Lab 3 Complete",
      "filename": "admin_Lab_3_Complete_20260530_150000.json",
      "created_by": "admin",
      "visibility": "private",
      "public_password_hash": null,
      "node_count": 23,
      "link_count": 41,
      "profile": "dev-account",
      "created_at": "2026-05-30T15:00:00Z"
    }
  ],
  "public": [
    {
      "id": 2,
      "name": "Demo Environment",
      "filename": "alice_Demo_Environment_20260530_160000.json",
      "created_by": "alice",
      "visibility": "public",
      "public_password_hash": "$2b$12$...",
      "node_count": 10,
      "link_count": 15,
      "profile": "demo",
      "created_at": "2026-05-30T16:00:00Z"
    }
  ]
}
```


---


### POST /api/snapshots/save 🔒


Save the current graph state to an encrypted snapshot file.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Request:**


```json
{
  "name": "Lab 3 Complete",
  "state": {
    "compromisedNodes": ["arn:aws:iam::123456789012:user/alice"],
    "edgeStatus": {},
    "nodePositions": {},
    "initialCompromisedArn": "arn:aws:iam::123456789012:user/alice",
    "visibleNodeIds": [],
    "visibleEdgeTypes": [],
    "filterInitialized": false,
    "showActiveEdgesOnly": false
  }
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | Yes | Display name for the snapshot |
| `state` | object | No | Full client-side UI state to persist |


**Response (200):**


```json
{
  "status": "ok",
  "name": "Lab 3 Complete",
  "nodes": 23,
  "links": 41
}
```


---


### POST /api/snapshots/load 🔒


Load a snapshot by name. Restores the graph into Neo4j and returns the full UI state.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Request:**


```json
{
  "name": "Lab 3 Complete",
  "password": "share_secret",
  "mode": "build"
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | Yes | Snapshot display name |
| `password` | string | Conditional | Required when loading another user's public snapshot |
| `mode` | string | No | `build` (default) — clears graph first. `extend` — merges. |


**Response (200):**


```json
{
  "status": "ok",
  "nodes": 23,
  "edges": 41,
  "state": {
    "compromisedNodes": ["arn:aws:iam::123456789012:user/alice"],
    "edgeStatus": {},
    "edgeManualOffset": {},
    "initialCompromisedArn": "arn:aws:iam::123456789012:user/alice",
    "visibleNodeIds": [],
    "visibleEdgeTypes": [],
    "knownNodeIds": [],
    "knownEdgeTypes": [],
    "filterInitialized": false,
    "showActiveEdgesOnly": false,
    "nodePositions": {},
    "activeProfile": "dev-account"
  }
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Missing name, or password required but not provided |
| `403` | Snapshot is private (not owner), or incorrect share password |
| `404` | Snapshot not found |
| `500` | Decryption failure or Neo4j error |


---


### DELETE /api/snapshots/\<name\> 🔒


Delete a snapshot. Only the owner or admin can delete.


| **Auth** | **Roles** |
|---|---|
| Required | Any (owner check enforced) |


**Response (200):**


```json
{
  "status": "ok"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `403` | Not the owner and not admin |
| `404` | Snapshot not found |


---


### POST /api/snapshots/\<name\>/visibility 🔒


Change a snapshot's visibility between private and public.


| **Auth** | **Roles** |
|---|---|
| Required | `admin`, `full` |


**Request:**


```json
{
  "visibility": "public",
  "password": "share_secret"
}
```


| Field | Type | Required | Notes |
|---|---|---|---|
| `visibility` | string | Yes | `private` or `public` |
| `password` | string | Conditional | Required when setting to `public` |


**Response (200):**


```json
{
  "status": "ok"
}
```


**Errors:**


| Code | Condition |
|---|---|
| `400` | Invalid visibility value, or missing password for public |
| `403` | Not the owner and not admin |
| `404` | Snapshot not found |


---


## Session API


Persist client-side UI state across page refreshes. State is stored per-user in server memory (not persisted to disk).


### GET /api/session/state 🔒


Retrieve the saved session state for the current user.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Response (200) — State exists:**


```json
{
  "has_state": true,
  "compromisedNodes": ["..."],
  "nodePositions": {"arn:...": {"x": 100, "y": 200}},
  "edgeStatus": {},
  "filterInitialized": true
}
```


**Response (200) — No state saved:**


```json
{
  "has_state": false
}
```


---


### POST /api/session/state 🔒


Save the full client-side state.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Request:** Any JSON object representing the client state.


```json
{
  "compromisedNodes": ["arn:aws:iam::123456789012:user/alice"],
  "nodePositions": {
    "arn:aws:iam::123456789012:user/alice": {"x": 150, "y": 300}
  },
  "edgeStatus": {},
  "filterInitialized": true,
  "showActiveEdgesOnly": false
}
```


**Response (200):**


```json
{
  "status": "ok"
}
```


---


### DELETE /api/session/state 🔒


Clear the saved session state for the current user.


| **Auth** | **Roles** |
|---|---|
| Required | Any |


**Response (200):**


```json
{
  "status": "ok"
}
```


---


## WebSocket Events


CloudSpider uses Socket.IO for real-time communication between the server and browser clients.


### Connection


The WebSocket server is configured with:
- **CORS:** All origins allowed (`cors_allowed_origins="*"`)
- **Async mode:** `gevent`
- **Client library:** Socket.IO v4.7.4 (loaded from CDN)


### Event: `log`


Real-time log streaming. All log messages from CloudSpider modules (`src.*`) are intercepted by a custom `SocketIOLogHandler` and emitted to all connected clients.


**Payload:**


```json
{
  "level": "INFO",
  "message": "2026-05-30 15:00:00,123 [INFO] src.discovery.extractor: Extracted 15 identities.",
  "logger": "src.discovery.extractor",
  "timestamp": 1748617200.123
}
```


| Field | Type | Description |
|---|---|---|
| `level` | string | Log level: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `message` | string | Formatted log message |
| `logger` | string | Logger name (module path) |
| `timestamp` | number | Unix timestamp (seconds since epoch) |


### Event: `pipeline_status`


Emitted by pipeline API endpoints to signal stage transitions.


**Payload:**


```json
{
  "stage": "graph_built",
  "message": "Graph build complete."
}
```


| Field | Type | Description |
|---|---|---|
| `stage` | string | Pipeline stage: `discovered`, `graph_built`, `error` |
| `message` | string | Human-readable status message |


---


## Endpoint Summary


| Method | Endpoint | Auth | Roles | Description |
|---|---|---|---|---|
| `POST` | `/api/auth/login` | — | Any | Login |
| `POST` | `/api/auth/logout` | 🔒 | Any | Logout |
| `GET` | `/api/auth/me` | 🔒 | Any | Current user identity |
| `GET` | `/api/admin/users` | 🔒 | admin | List users |
| `POST` | `/api/admin/users` | 🔒 | admin | Create user |
| `DELETE` | `/api/admin/users/<username>` | 🔒 | admin | Delete user |
| `PUT` | `/api/admin/users/<username>/role` | 🔒 | admin | Change role |
| `PUT` | `/api/admin/password` | 🔒 | admin | Change password |
| `GET` | `/api/credentials` | 🔒 | Any | List profiles |
| `POST` | `/api/credentials` | 🔒 | admin, full | Add profile |
| `DELETE` | `/api/credentials/<name>` | 🔒 | admin, full | Remove profile |
| `POST` | `/api/credentials/<name>/activate` | 🔒 | admin, full | Activate profile |
| `GET` | `/api/credentials/active` | 🔒 | Any | Get active profile |
| `POST` | `/api/pipeline/discover` | 🔒 | admin, full | Run discovery |
| `POST` | `/api/pipeline/build` | 🔒 | admin, full | Build graph |
| `POST` | `/api/pipeline/run-all` | 🔒 | admin, full | Full pipeline |
| `GET` | `/api/pipeline/status` | 🔒 | Any | Pipeline stage |
| `GET` | `/api/graph` | 🔒 | Any | Fetch graph |
| `DELETE` | `/api/graph` | 🔒 | admin, full | Clear graph |
| `POST` | `/api/pathfinder/query` | 🔒 | Any | Find paths |
| `POST` | `/api/action/execute` | 🔒 | admin, full | Execute action |
| `GET` | `/api/snapshots` | 🔒 | Any | List snapshots |
| `POST` | `/api/snapshots/save` | 🔒 | admin, full | Save snapshot |
| `POST` | `/api/snapshots/load` | 🔒 | Any | Load snapshot |
| `DELETE` | `/api/snapshots/<name>` | 🔒 | Any* | Delete snapshot |
| `POST` | `/api/snapshots/<name>/visibility` | 🔒 | admin, full | Set visibility |
| `GET` | `/api/session/state` | 🔒 | Any | Get session state |
| `POST` | `/api/session/state` | 🔒 | Any | Save session state |
| `DELETE` | `/api/session/state` | 🔒 | Any | Clear session state |


> [!NOTE]
> \* Snapshot deletion uses ownership checks rather than role checks — only the snapshot owner or an admin can delete a snapshot.
