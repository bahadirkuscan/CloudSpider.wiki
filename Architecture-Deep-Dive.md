# Architecture Deep Dive


This page provides a comprehensive walkthrough of CloudSpider's internal architecture — from AWS credential ingestion through graph construction to privilege-escalation path discovery and action execution.


---


## 1. Pipeline Overview


CloudSpider operates as a sequential pipeline. AWS credentials feed into the Discovery Engine, which extracts identity and resource metadata. That data flows into the Graph Constructor, which uses the Policy Evaluator to determine exploitable edges, and writes the result into a per-user Neo4j graph. The Pathfinder then traverses that graph to discover privilege escalation paths, and the Action Executor can carry out real AWS API calls along those paths.


```mermaid
flowchart LR
    A["AWS Credentials"] --> B["Discovery Engine<br/>(Extractor)"]
    B --> C["Identities<br/>(Users, Roles, Groups)"]
    B --> D["Resources<br/>(S3, Lambda, EC2, RDS)"]
    C --> E["Graph Constructor<br/>(GraphBuilder)"]
    D --> E
    E <--> F["Policy Evaluator<br/>(PolicyEvaluator)"]
    E --> G["Neo4j Graph<br/>(per-user isolation)"]
    G --> H["Pathfinder<br/>(BFS Analyst)"]
    H --> I["Escalation Paths"]
    I --> J["Action Execution<br/>(Real AWS API Calls)"]
```


| Stage | Module | Key Class | Purpose |
|---|---|---|---|
| Discovery | `src.discovery.extractor` | `Extractor` | Enumerate IAM principals and AWS resources via Boto3 |
| Evaluation | `src.evaluator.engine` | `PolicyEvaluator` | Simulate AWS IAM policy evaluation to determine effective permissions |
| Graph Build | `src.graph.builder` | `GraphBuilder` | Create Neo4j nodes and permission-based edges |
| Pathfinding | `src.pathfinder.analyst` | `PathfinderAnalyst` | BFS over in-memory graph data to find all shortest escalation paths |
| Orchestration | `src.gui.orchestrator` | `Orchestrator` | Coordinate the pipeline, manage credentials, execute actions, handle snapshots |
| GUI | `src.gui.app` | Flask + SocketIO | REST API, WebSocket log streaming, D3.js visualization |


---


## 2. Discovery Engine


**Source:** [`src/discovery/extractor.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/discovery/extractor.py)


The `Extractor` class uses Boto3 to enumerate the target AWS account. It produces two output collections:


- **Identities** — IAM Users, Roles, and Groups (modeled as `Identity` objects)
- **Resources** — S3 buckets, Lambda functions, EC2 instances, RDS instances (modeled as `Resource` objects)


### 2.1 Identity Extraction


Identity extraction runs in three phases, in strict order:


#### Phase 1: Groups


Groups are extracted first because user extraction needs to look up group-inherited policies.


- Lists all IAM groups via `list_groups` (paginated)
- For each group, collects **inline policies** (`list_group_policies` → `get_group_policy`) and **managed policies** (`list_attached_group_policies` → `get_policy` → `get_policy_version`)
- Creates a `GROUP`-type `Identity` node
- Stores policies in a lookup map (`group_policies_map`) for user inheritance


#### Phase 2: Users


For each IAM user:


1. **Inline policies** — enumerated via `list_user_policies` + `get_user_policy`
2. **Managed policies** — enumerated via `list_attached_user_policies`, with each policy document fetched and cached via `_get_managed_policy_document`
3. **Group memberships** — `list_groups_for_user` produces the group names, which are stored in `metadata['_group_names']` for the Graph Builder to create `MEMBER_OF` edges
4. **Group-inherited policies** — resolved from the `group_policies_map` built in Phase 1
5. **Permissions boundary** — fetched via `get_user` if the user has a `PermissionsBoundary` attached


The resulting `Identity` object carries the user's own policies, group-inherited policies, and permissions boundary as separate fields.


#### Phase 3: Roles


For each IAM role:


1. **Inline policies** — `list_role_policies` + `get_role_policy`
2. **Managed policies** — `list_attached_role_policies` + cached fetch
3. **Permissions boundary** — `get_role` if present
4. **Trust policy** — carried in `metadata['AssumeRolePolicyDocument']` (provided by the `list_roles` response itself)


### 2.2 Resource Extraction


| Resource Type | AWS API | Node Type | ARN Construction | Metadata Captured |
|---|---|---|---|---|
| S3 Bucket | `s3:ListBuckets` | `STORAGE` | `arn:aws:s3:::{BucketName}` | `CreationDate` |
| EC2 Instance | `ec2:DescribeInstances` | `COMPUTE` | `arn:aws:ec2:{region}:{account}:instance/{id}` | `State`, `InstanceType` |
| Lambda Function | `lambda:ListFunctions` | `COMPUTE` | Uses the `FunctionArn` from the API response | `Runtime`, `Role` (execution role ARN) |
| RDS Instance | `rds:DescribeDBInstances` | `STORAGE` | Uses the `DBInstanceArn` from the API response | `Engine`, `DBInstanceStatus` |


### 2.3 Policy Caching


Managed policy documents are cached in `_policy_cache` (keyed by policy ARN) to avoid redundant API calls when the same managed policy is attached to multiple principals.


### 2.4 Data Models


**Source:** [`src/models/common.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/models/common.py)


All extracted data is modeled with Pydantic v2:


```python
class NodeType(str, Enum):
    USER = "USER"
    ROLE = "ROLE"
    GROUP = "GROUP"
    COMPUTE = "COMPUTE"
    STORAGE = "STORAGE"

class Identity(BaseModel):
    id: str           # ARN
    name: str         # Friendly name
    type: NodeType
    metadata: Dict[str, Any]
    policies: List[Dict[str, Any]]
    group_policies: List[Dict[str, Any]]        # Inherited from groups
    permissions_boundary: Optional[Dict[str, Any]]
    scps: List[Dict[str, Any]]                  # Service Control Policies

class Resource(BaseModel):
    id: str           # ARN
    name: str         # Friendly name
    type: NodeType
    metadata: Dict[str, Any]
    policies: List[Dict[str, Any]]              # Resource-based policies
```


---


## 3. Policy Evaluator


**Source:** [`src/evaluator/engine.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/evaluator/engine.py) · [`src/evaluator/conditions.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/evaluator/conditions.py) · [`src/evaluator/utils.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/evaluator/utils.py)


The `PolicyEvaluator` is CloudSpider's custom IAM evaluation engine. It simulates the AWS policy evaluation algorithm to determine whether a given identity is allowed to perform a specific action on a target resource.


### 3.1 Evaluation Zones


The core `is_allowed()` method evaluates permissions across four zones, modeled after [AWS's IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html):


```mermaid
flowchart TD
    A["Start: is_allowed(action, resource)"] --> B["Zone 1: Base Policy Evaluation"]
    B --> B1{"Explicit Deny<br/>found?"}
    B1 -- Yes --> DENY["❌ DENY"]
    B1 -- No --> B2["Evaluate resource-based policies"]
    B2 --> B3{"Any Allow<br/>found?"}
    B3 -- No --> DENY
    B3 -- Yes --> C["Zone 2: Permissions Boundary"]
    C --> C1{"Boundary attached?"}
    C1 -- No --> D["Zone 3: SCP Evaluation"]
    C1 -- Yes --> C2{"Boundary allows<br/>action?"}
    C2 -- No --> DENY
    C2 -- Yes --> D
    D --> D1{"SCPs attached?"}
    D1 -- No --> E["Zone 4: Session Policies"]
    D1 -- Yes --> D2{"SCP allows<br/>action?"}
    D2 -- No --> DENY
    D2 -- Yes --> E
    E --> E1{"Session policies<br/>provided?"}
    E1 -- No --> ALLOW["✅ ALLOW"]
    E1 -- Yes --> E2{"Session allows<br/>action?"}
    E2 -- No --> DENY
    E2 -- Yes --> ALLOW
```


| Zone | Policy Source | Rule |
|---|---|---|
| **1. Base** | Identity policies + group-inherited policies + resource-based policies | Must find at least one Allow. An explicit Deny anywhere immediately overrides. |
| **2. Permissions Boundary** | `permissions_boundary` field on the Identity | Acts as a ceiling — the action must also be allowed by the boundary. Deny or no-Allow → deny. |
| **3. SCPs** | `scps` field on the Identity | Organization-level guardrails. Deny or no-Allow → deny. |
| **4. Session Policies** | Passed at call time (e.g., for assumed-role sessions) | Further restricts the effective permissions. Deny or no-Allow → deny. |


### 3.2 Statement Matching


Each policy set is evaluated by `_eval_policy_set()`, which iterates over every statement and checks:


1. **Principal** (resource-based policies only) — supports `Principal: "*"`, `Principal: {"AWS": [...]}`, and `NotPrincipal`
2. **Action / NotAction** — wildcard matching (`*`, `?`) with policy variable expansion
3. **Resource / NotResource** — wildcard matching with policy variable expansion
4. **Condition** — full condition block evaluation (see below)


### 3.3 NotAction and NotResource


Both `NotAction` and `NotResource` are fully supported. They invert the match logic:


- `NotAction: ["iam:*"]` matches any action that is **not** an IAM action
- `NotResource: ["arn:aws:s3:::secret-bucket"]` matches any resource **except** that bucket


### 3.4 Wildcards and Policy Variables


**Wildcard matching** (`src/evaluator/utils.py`) uses Python's `fnmatch` module:
- `*` matches any sequence of characters
- `?` matches any single character
- Actions are matched case-insensitively; ARNs are matched case-sensitively


**Policy variable expansion** substitutes `${variable}` placeholders from the evaluation context:


```python
# Example: "${aws:username}" → "alice" when context = {"aws:username": "alice"}
expand_policy_variables("arn:aws:s3:::bucket/${aws:username}/*", context)
# → "arn:aws:s3:::bucket/alice/*"
```


### 3.5 Condition Operators


**Source:** [`src/evaluator/conditions.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/evaluator/conditions.py)


The condition evaluator supports 12+ AWS condition operators across 6 families:


| Family | Operators |
|---|---|
| **String** | `StringEquals`, `StringNotEquals`, `StringEqualsIgnoreCase`, `StringNotEqualsIgnoreCase`, `StringLike`, `StringNotLike` |
| **Numeric** | `NumericEquals`, `NumericNotEquals`, `NumericLessThan`, `NumericLessThanEquals`, `NumericGreaterThan`, `NumericGreaterThanEquals` |
| **Date** | `DateEquals`, `DateNotEquals`, `DateLessThan`, `DateLessThanEquals`, `DateGreaterThan`, `DateGreaterThanEquals` |
| **Bool** | `Bool` |
| **IP Address** | `IpAddress`, `NotIpAddress` |
| **ARN** | `ArnLike`, `ArnEquals`, `ArnNotLike`, `ArnNotEquals` |
| **Other** | `Null`, `BinaryEquals` |


**Set operators** modify how multi-valued keys are evaluated:


- `ForAnyValue:` — at least one context value must match at least one expected value
- `ForAllValues:` — every context value must match at least one expected value


**Modifiers:**


- `...IfExists` — if the condition key is not present in the context, the condition is treated as met (instead of failing)


> [!IMPORTANT]
> The evaluator follows a **fail-closed** strategy: any unhandled condition operator type causes the condition to evaluate to `False`, preventing false-positive permission grants.


---


## 4. Graph Constructor


**Source:** [`src/graph/builder.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/graph/builder.py)


The `GraphBuilder` translates Pydantic extraction models into a Neo4j directed graph and evaluates IAM policies to create permission-based edges.


### 4.1 Neo4j Integration


- Connects to Neo4j 5.16 via the Bolt protocol (`bolt://localhost:7687`)
- Managed automatically via Docker Compose — no manual container orchestration needed
- Uses `MERGE` for idempotent node/edge creation
- Retry logic (5 attempts, 3-second intervals) on initial connection


### 4.2 Node Types


Each node is labeled with its `NodeType` value and carries two mandatory properties:


| Label | Maps From | Properties |
|---|---|---|
| `USER` | IAM Users | `arn`, `name`, `_owner` |
| `ROLE` | IAM Roles | `arn`, `name`, `_owner` |
| `GROUP` | IAM Groups | `arn`, `name`, `_owner` |
| `COMPUTE` | Lambda Functions, EC2 Instances | `arn`, `name`, `_owner` |
| `STORAGE` | S3 Buckets, RDS Instances | `arn`, `name`, `_owner` |


### 4.3 Edge Types


The Graph Constructor evaluates IAM policies to discover 17 edge types across 5 categories. Each edge represents a specific exploitable action or structural relationship.


#### Credential Access Edges


These edges compromise the target — they grant the attacker direct access to the target's credentials.


| Edge Type | AWS Action(s) | Source → Target | Prerequisites | Execution Behavior |
|---|---|---|---|---|
| `ASSUME_ROLE` | `sts:AssumeRole` | Identity → Role | Identity policy allows `sts:AssumeRole` on target role ARN **AND** the role's trust policy allows the identity as a principal. | Returns temporary STS credentials for the role. Credentials are auto-registered and activated. |
| `CreateAccessKey` | `iam:CreateAccessKey` | Identity → User | Identity policy allows `iam:CreateAccessKey` on target user ARN. | Creates a new long-term access key pair for the target user. Credentials are auto-registered. |
| `CreateLoginProfile` | `iam:CreateLoginProfile` or `iam:UpdateLoginProfile` | Identity → User | Identity policy allows either action on target user ARN. | Sets or resets the target user's console password. Returns the generated password. |


#### Policy Modification Edges


These edges are stepping stones — they modify the target's permissions but do **not** grant the attacker direct access. A subsequent step (e.g., `ASSUME_ROLE`) is required to leverage the modification.


| Edge Type | AWS Action(s) | Source → Target | Prerequisites | Execution Behavior |
|---|---|---|---|---|
| `PutUserPolicy` | `iam:PutUserPolicy` | Identity → User | Identity policy allows `iam:PutUserPolicy` on target user ARN. | Injects an admin inline policy (`Action: *, Resource: *`) onto the target user. |
| `AttachUserPolicy` | `iam:AttachUserPolicy` | Identity → User | Identity policy allows `iam:AttachUserPolicy` on target user ARN. | Attaches `AdministratorAccess` managed policy to the target user. |
| `PutRolePolicy` | `iam:PutRolePolicy` | Identity → Role | Identity policy allows `iam:PutRolePolicy` on target role ARN. | Injects an admin inline policy onto the target role. Assume the role to use escalated permissions. |
| `AttachRolePolicy` | `iam:AttachRolePolicy` | Identity → Role | Identity policy allows `iam:AttachRolePolicy` on target role ARN. | Attaches `AdministratorAccess` to the target role. Assume the role to use it. |
| `UpdateAssumeRolePolicy` | `iam:UpdateAssumeRolePolicy` | Identity → Role | Identity policy allows `iam:UpdateAssumeRolePolicy` on target role ARN. | Rewrites the role's trust policy to allow the current caller to assume it. |
| `PutGroupPolicy` | `iam:PutGroupPolicy` | Identity → Group | Identity policy allows `iam:PutGroupPolicy` on target group ARN. | Injects an admin inline policy onto the group. All members inherit these permissions. |
| `AttachGroupPolicy` | `iam:AttachGroupPolicy` | Identity → Group | Identity policy allows `iam:AttachGroupPolicy` on target group ARN. | Attaches `AdministratorAccess` to the group. All members inherit the policy. |
| `AddUserToGroup` | `iam:AddUserToGroup` | Identity → Group | Identity policy allows `iam:AddUserToGroup` on target group ARN. | Adds the current caller's IAM user to the target group, inheriting its policies. |
| `CreatePolicyVersion` | `iam:CreatePolicyVersion` | Identity → Self | Identity policy allows `iam:CreatePolicyVersion` on a customer-managed policy attached to itself. | Self-mutation: rewrites the managed policy with admin permissions and sets as default version. Handles the AWS 5-version limit. |


#### Service-Based Execution Edges


| Edge Type | AWS Action(s) | Source → Target | Prerequisites | Execution Behavior |
|---|---|---|---|---|
| `PASS_ROLE` | `iam:PassRole` | Identity → Role | Identity policy allows `iam:PassRole` on target role ARN. Conditions like `iam:PassedToService` are evaluated using the role's trust policy. | Informational: PassRole is exercised implicitly when calling services like Lambda or EC2. |
| `CanUpdateFunction` | `lambda:UpdateFunctionCode` or `lambda:CreateFunction` | Identity → Lambda | Identity policy allows either action on target Lambda ARN. | Deploys a credential-extraction payload, invokes it, harvests execution role credentials, and restores the original code. |
| `CanInvokeFunction` | `lambda:InvokeFunction` | Identity → Lambda | Identity policy allows `lambda:InvokeFunction` on target Lambda ARN. | Invokes the Lambda function with an empty payload and returns the response. |
| `CanRunInstance` | `ec2:RunInstances` | Identity → EC2 | Identity policy allows `ec2:RunInstances`. | Informational: confirms authorization. Actual launch requires AMI, subnet, and instance type parameters. |


#### Structural Edges


These edges are derived from metadata during discovery — no IAM policy evaluation is needed.


| Edge Type | Meaning | Source → Target | Derivation |
|---|---|---|---|
| `MEMBER_OF` | User belongs to an IAM group | User → Group | Extracted from group membership metadata during discovery. |
| `USES_ROLE` | Lambda function executes as this IAM role | Lambda → Role | Extracted from Lambda function configuration during discovery. |


#### Data Access Edges


| Edge Type | AWS Action(s) | Source → Target | Prerequisites | Execution Behavior |
|---|---|---|---|---|
| `HAS_ACCESS` | `s3:GetObject`, `s3:PutObject`, `s3:ListBucket`, `s3:*`, `rds:DescribeDBInstances`, `rds:*` | Identity → S3/RDS | Identity policy allows any read/write action on the target resource. | S3: lists bucket objects. RDS: describes the DB instance and returns endpoint info. |


### 4.4 Edge Construction Logic


The `build_edges()` method works in three passes:


1. **Structural edges** — iterates identities to create `MEMBER_OF` (User → Group) and resources to create `USES_ROLE` (Lambda → Role) edges from metadata
2. **Permission-based edges** — for every (identity, target) pair where the identity is not a GROUP, creates a `PolicyEvaluator` and checks each possible action. Groups are skipped because they do not directly perform actions; their policies are inherited by member users
3. **Self-mutation edges** — separately checks each identity for `CreatePolicyVersion` permission on its own customer-managed policies


> [!NOTE]
> The `ASSUME_ROLE` edge requires **dual authorization**: the identity's own policy must allow `sts:AssumeRole` on the target role, **and** the role's trust policy (`AssumeRolePolicyDocument`) must list the identity (or its account root) as a trusted principal. The `_check_trust_policy_allows()` method implements this second check.


---


## 5. Pathfinder


**Source:** [`src/pathfinder/analyst.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/pathfinder/analyst.py)


The `PathfinderAnalyst` finds privilege escalation paths using **BFS in Python** over in-memory graph data. It operates on the same `{nodes, links}` data structure that the GUI visualizes — if an edge is visible on screen, the pathfinder will find it.


### 5.1 How It Works


1. The `Orchestrator` fetches the current graph from Neo4j via `get_graph_data()`
2. The graph data (nodes + links) is passed to `PathfinderAnalyst.__init__()`, which builds an **adjacency list** (`source_arn → [(target_arn, rel_type), ...]`) and a **name lookup** (`arn → friendly_name`)
3. `find_shortest_paths(start_arn, target_arn)` runs a BFS that tracks **all** shortest paths at the same hop count


### 5.2 All-Shortest-Paths BFS


The BFS uses a `best_dist` dictionary to allow re-visiting a node at the **same** depth (but not at a greater depth). This ensures all parallel shortest paths are captured:


```python
# Simplified BFS core
queue = deque([(start_arn, [])])
best_dist = {start_arn: 0}
found = []
target_depth = None

while queue:
    current, path = queue.popleft()
    depth = len(path)
    if target_depth is not None and depth > target_depth:
        break  # All shortest paths found
    if current == target_arn:
        found.append(path)
        target_depth = depth
        continue
    for neighbor, rel_type in adj.get(current, []):
        next_depth = depth + 1
        if neighbor not in best_dist or best_dist[neighbor] >= next_depth:
            best_dist[neighbor] = next_depth
            queue.append((neighbor, path + [step]))
```


### 5.3 Output Format


Each path is a list of edge dicts:


```json
[
  {
    "from_arn": "arn:aws:iam::123456789012:user/alice",
    "from_name": "alice",
    "to_arn": "arn:aws:iam::123456789012:role/admin-role",
    "to_name": "admin-role",
    "relationship": "ASSUME_ROLE"
  }
]
```


> [!NOTE]
> Although Cypher query templates exist in `src/pathfinder/queries.py`, the live pathfinding uses Python BFS exclusively. This ensures the pathfinder operates on exactly the same data that the GUI displays.


---


## 6. Action Execution


**Source:** [`src/gui/orchestrator.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/gui/orchestrator.py) — `execute_action()` method


When a user clicks a graph edge in the GUI, CloudSpider can execute the corresponding real AWS API call. Each of the 17 edge types has a dedicated handler in the `Orchestrator.execute_action()` method.


### 6.1 Credential Access Handlers


| Edge Type | Handler Behavior |
|---|---|
| **ASSUME_ROLE** | Calls `sts:AssumeRole` with a `CloudSpider-AssumeRole` session name. Returns temporary credentials (`AccessKeyId`, `SecretAccessKey`, `SessionToken`, `Expiration`). |
| **CreateAccessKey** | Calls `iam:CreateAccessKey` for the target user. Returns a new long-term key pair. |
| **CreateLoginProfile** | Generates a random password (`CloudSpider-Tmp!` + random hex). Tries `iam:CreateLoginProfile` first; falls back to `iam:UpdateLoginProfile` if the profile already exists. |


### 6.2 Policy Modification Handlers


| Edge Type | Handler Behavior |
|---|---|
| **PutUserPolicy** | Injects an inline policy named `CloudSpider-Escalation` with `{"Effect": "Allow", "Action": "*", "Resource": "*"}` onto the target user. |
| **AttachUserPolicy** | Attaches the `arn:aws:iam::aws:policy/AdministratorAccess` managed policy to the target user. |
| **PutRolePolicy** | Same inline admin policy injection, but onto a role. |
| **AttachRolePolicy** | Attaches `AdministratorAccess` to a role. |
| **UpdateAssumeRolePolicy** | Rewrites the role's trust policy to include the current caller's ARN and account root as trusted principals, enabling `sts:AssumeRole`. |
| **PutGroupPolicy** | Injects `CloudSpider-Escalation` inline admin policy onto a group. All members inherit. |
| **AttachGroupPolicy** | Attaches `AdministratorAccess` to a group. |
| **AddUserToGroup** | Resolves the current caller's IAM username from STS, then calls `iam:AddUserToGroup`. Fails if the caller is not an IAM user. |
| **CreatePolicyVersion** | Self-mutation handler. Lists customer-managed policies attached to the target identity, attempts `iam:CreatePolicyVersion` on each one with admin permissions. Handles the AWS 5-version limit by deleting the oldest non-default version first. |


### 6.3 Service-Based Handlers


| Edge Type | Handler Behavior |
|---|---|
| **PASS_ROLE** | Informational only — returns a message confirming the PassRole permission is authorized. PassRole is exercised implicitly when calling services like Lambda or EC2. |
| **CanUpdateFunction** | Full credential harvesting workflow (see below). |
| **CanInvokeFunction** | Calls `lambda:Invoke` with an empty payload and returns the function's response. |
| **CanRunInstance** | Informational — confirms `ec2:RunInstances` authorization. Actual launch requires additional parameters. |


### 6.4 Lambda Credential Harvesting (CanUpdateFunction)


The `CanUpdateFunction` handler implements a complete credential extraction workflow:


1. **Backup** — downloads the Lambda's current deployment package
2. **Deploy payload** — uploads a Python function that reads the execution role credentials from the Lambda environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`)
3. **Update configuration** — sets the handler to `index.handler` and runtime to `python3.12`
4. **Wait** — polls the function state until `Active` + `LastUpdateStatus: Successful`
5. **Invoke** — executes the payload to harvest the execution role's temporary credentials
6. **Restore** — re-uploads the original code and restores the original handler and runtime


### 6.5 Structural and Data Access Handlers


| Edge Type | Handler Behavior |
|---|---|
| **MEMBER_OF** | Informational — describes the user-group membership relationship. |
| **USES_ROLE** | Informational — describes that the Lambda executes as the target role. |
| **HAS_ACCESS** | For S3: calls `s3:ListObjectsV2` on the bucket. For RDS: calls `rds:DescribeDBInstances` and returns endpoint, engine, and status. Falls back to a policy-confirmed message if the probe call fails. |


---


## 7. Multi-User Graph Isolation


CloudSpider supports multiple simultaneous users, each with their own isolated graph.


### 7.1 Implementation


- Every Neo4j node carries an `_owner` property set to the authenticated username
- Every Cypher query filters by `{_owner: $owner}` to scope results to the current user
- Each user gets their own `Orchestrator` instance, stored in `_orchestrators` (a module-level dict keyed by username)
- When a user is deleted by an admin, their orchestrator is removed and their Neo4j graph data is cleared


```python
# Node creation — owner scoped
MERGE (n:USER {arn: $arn, _owner: $owner})
SET n.name = $name

# Relationship creation — both endpoints must belong to the same owner
MATCH (a {arn: $source_arn, _owner: $owner}),
      (b {arn: $target_arn, _owner: $owner})
MERGE (a)-[r:ASSUME_ROLE]->(b)

# Graph clear — only deletes the current user's nodes
MATCH (n {_owner: $owner}) DETACH DELETE n
```


### 7.2 Per-User Orchestrator


The `get_orchestrator()` function in `app.py` creates a new `Orchestrator` on first access for each logged-in user:


```python
_orchestrators = {}  # username -> Orchestrator

def get_orchestrator() -> Orchestrator:
    username = current_user.username
    if username not in _orchestrators:
        _orchestrators[username] = Orchestrator(owner=username)
    return _orchestrators[username]
```


This means each user has their own:
- Credential store (in-memory)
- Pipeline state (idle/discovering/building/etc.)
- Discovery results (identities + resources)
- Neo4j graph (scoped by `_owner`)


---


## 8. Snapshot System


**Source:** [`src/gui/orchestrator.py`](file:///c:/Users/ASUS/Desktop/CloudSpider/CloudSpider/src/gui/orchestrator.py) — `save_graph()` / `load_graph_from_file()` methods


Snapshots persist the complete state of a CloudSpider session — graph data, credentials, UI state, and pipeline configuration — to an encrypted file on the server.


### 8.1 Encryption


Snapshots use **server-key encryption**:


1. A Fernet-compatible key is derived from the `FLASK_SECRET_KEY` environment variable using **PBKDF2-HMAC-SHA256** (100,000 iterations) with a fixed salt
2. The full payload is serialized to JSON and encrypted with Fernet symmetric encryption
3. The encrypted ciphertext is stored in a JSON envelope file on disk


```mermaid
flowchart LR
    A["FLASK_SECRET_KEY"] --> B["PBKDF2-HMAC-SHA256<br/>(100k iterations)"]
    B --> C["Fernet Key"]
    D["Snapshot Payload<br/>(JSON)"] --> E["Fernet.encrypt()"]
    C --> E
    E --> F["Encrypted File<br/>(.json envelope)"]
```


### 8.2 Persisted State


Each snapshot captures the complete session state:


| Category | Fields |
|---|---|
| **Graph data** | `nodes`, `links` |
| **Credentials** | Full credential store (access key, secret key, session token, region, identity), active profile name |
| **Compromised state** | `compromised_nodes`, `initial_compromised_arn` |
| **Edge state** | `edge_status` (taken/not-taken), `edge_manual_offset` |
| **Filter state** | `visible_node_ids`, `visible_edge_types`, `known_node_ids`, `known_edge_types`, `filter_initialized`, `show_active_edges_only` |
| **UI state** | `node_positions` (x, y coordinates for each node) |


### 8.3 Metadata Storage


Snapshot metadata is stored in SQLite (via `db.py`) separately from the encrypted file:


| Column | Description |
|---|---|
| `name` | Display name chosen by the user |
| `filename` | Generated filename: `{username}_{safe_name}_{timestamp}.json` |
| `created_by` | Username of the snapshot creator |
| `visibility` | `private` or `public` |
| `public_password_hash` | bcrypt hash of the share password (when public) |
| `node_count` | Number of nodes at save time |
| `link_count` | Number of links at save time |
| `profile` | Active credential profile name at save time |
| `created_at` | ISO 8601 timestamp |


### 8.4 Visibility Controls


- **Private** (default) — only the snapshot owner (and admins) can load it
- **Public** — any user can load it, but a **password** is required. The password is set by the owner when changing visibility to public and is stored as a bcrypt hash


### 8.5 Loading a Snapshot


When a snapshot is loaded:


1. The encrypted file is decrypted with the server key
2. In `build` mode, the user's existing Neo4j graph is cleared; in `extend` mode, the snapshot is merged
3. Nodes and relationships are re-created in Neo4j with `MERGE`
4. Stored credentials are restored into the user's Orchestrator
5. The full UI state (compromised nodes, edge statuses, positions, filters) is returned to the frontend for restoration
