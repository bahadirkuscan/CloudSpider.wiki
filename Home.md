# CloudSpider: A Graph-Based Framework for Automating Transitive Privilege Escalation Discovery in AWS IAM

CloudSpider is a security analysis framework that maps AWS IAM environments as directed graphs to uncover multi-step privilege escalation paths. Rather than flagging isolated misconfigurations, CloudSpider models the full identity and permission landscape of a single AWS account — IAM principals, compute resources, storage assets, and their interconnecting policies — to discover how a low-privileged entry point can be chained into a full administrative compromise.

In modern AWS environments, manual auditing of IAM permissions is increasingly infeasible due to:

- **Permission Complexity:** IAM evaluation involves multiple overlapping policy layers (identity-based, resource-based, SCPs, permissions boundaries, and session policies) with non-binary outcomes.
- **Transitive Trust:** A user who can assume a role, which can pass another role to a Lambda function, which has access to sensitive data — these indirect chains are invisible to flat permission audits.
- **Ephemeral Assets:** Lambda functions and EC2 instances carry temporary credentials that are frequently over-privileged yet overlooked during static reviews.

CloudSpider addresses these gaps by combining graph-based analysis with real AWS API action execution, enabling both discovery and validated exploitation of transitive privilege escalation paths.

---

## Getting Started

CloudSpider runs as a two-container Docker stack (Flask application + Neo4j database). No local Python environment or manual database setup is required.

```bash
docker compose up -d
```

Once running, open **http://localhost:5000** in your browser.

On first launch, CloudSpider auto-generates a random admin password and prints it to the application container logs. Retrieve it with:

```bash
docker compose logs app | grep "Password"
```

Sign in with username `admin` and the displayed password. From there you can create additional user accounts with `full` or `readonly` roles via the admin panel.

For full setup instructions, prerequisites, and project structure details, see the [main README](https://github.com/bahadirkuscan/CloudSpider/blob/main/README.md).

---

## Current Capabilities

- **17 Edge Types** across 5 categories (Credential Access, Policy Modification, Service-Based Execution, Structural, Data Access) covering `sts:AssumeRole`, `iam:CreateAccessKey`, `iam:PutUserPolicy`, `lambda:UpdateFunctionCode`, and more.
- **Real Action Execution:** Every discovered edge can be executed as a live AWS API call. Credential-granting actions (e.g., AssumeRole, CreateAccessKey) automatically register harvested credentials. Lambda exploitation deploys a credential-extraction payload, invokes it, harvests the execution role's credentials, and restores the original code.
- **Custom IAM Policy Evaluator:** Implements AWS’s 6-zone evaluation logic (Explicit Deny → SCP → Resource-based → Permissions Boundary → Session → Identity) with full support for `NotAction`, `NotResource`, wildcards, policy variables, and 12+ condition operators.
- **Interactive D3.js Graph Visualization:** Force-directed graph with color-coded nodes, styled edges, drag/zoom/pan, click-to-execute actions, and real-time path highlighting.
- **Encrypted Graph Snapshots:** Save and reload graph state using PBKDF2 + Fernet encryption. Snapshots support private/public visibility and password-protected sharing.
- **Multi-User Isolation:** Per-user Neo4j graph isolation via `_owner` property. Three user roles: admin, full, and readonly.
- **Real-Time Logging:** Flask-SocketIO streams pipeline progress to the browser in real time.
- **11 Terraform Labs** across 4 difficulty levels (Easy, Medium, Hard, Extras) providing purpose-built vulnerable AWS environments for validation and learning.
- **Auto-Filtering for Large Graphs:** Graphs exceeding 100 edges are automatically filtered using BFS from the compromised node to keep the visualization manageable.
- **Session Persistence:** Node positions, edge statuses, filter state, and compromised node markers are preserved across page reloads.

---

## System Architecture

CloudSpider is engineered as a multi-tier data pipeline with six core components:

### I. Discovery Engine

Uses the Python Boto3 SDK to perform recursive metadata extraction from a target AWS account. Captures IAM principals (Users, Roles, Groups), compute resources (EC2 instances, Lambda functions), and storage assets (S3 buckets, RDS instances). Handles API pagination natively and maps all extracted data to shared Pydantic models.

### II. Policy Evaluator

A custom-built evaluation engine that parses JSON policy documents to resolve effective permission sets by simulating AWS’s internal evaluation algorithm. Processes inline, managed, group-inherited, and resource-based policies. Implements all six evaluation zones: Explicit Deny, Organization SCPs, Resource-based policies, Permissions Boundaries, Session policies, and Identity-based policies.

### III. Graph Constructor

Maps the extracted environment into a Neo4j graph database. Creates typed nodes (USER, ROLE, COMPUTE, STORAGE, GROUP) and uses the Policy Evaluator to determine which privilege escalation edges exist between them. Supports 17 distinct edge types. Per-user graph isolation is enforced via an `_owner` property on all nodes.

### IV. Pathfinding Analyst

Applies Breadth-First Search over in-memory graph data (loaded from Neo4j) to discover all shortest privilege escalation paths between a compromised entry point and a target node. Returns every path that ties for the shortest hop count, giving a complete view of lateral movement options.

### V. Interactive GUI

A Flask-served single-page application with a D3.js force-directed graph visualization. Provides credential management, one-click pipeline execution, pathfinder queries, click-to-execute action modals, and encrypted snapshot save/load — all with real-time WebSocket log streaming.

### VI. Authentication Layer

Flask-Login with SQLite and bcrypt password hashing. Supports three roles: **admin** (full access + user management), **full** (pipeline execution + graph interaction), and **readonly** (view-only access to shared graphs). Admin credentials are randomly generated on first run.

For a detailed walkthrough of each component, see the [Architecture Deep Dive](Architecture-Deep-Dive) page.

---

## Feature Comparison

| Capability | PMapper | Pacu | CloudSpider |
| :--- | :---: | :---: | :---: |
| Graph-based IAM modeling | Yes | No | Yes |
| Multi-step transitive path discovery | Limited | No (1-2 step) | Yes (full BFS) |
| Real AWS action execution | No | Yes | Yes |
| Interactive graph visualization | No | No | Yes (D3.js) |
| Custom IAM policy evaluation engine | Yes | No | Yes (6-zone) |
| Condition operator support | Partial | No | 12+ operators |
| Encrypted graph snapshots | No | No | Yes |
| Multi-user access with role-based control | No | No | Yes |
| Terraform practice labs | No | No | 11 labs |
| Active maintenance | Archived | Active | Active |

**PMapper** is a graph-based audit tool focused on offline snapshot analysis. It identifies privilege escalation paths but does not execute them, making it well-suited for read-only security reviews.

**Pacu** is an active exploitation framework offering a broad library of AWS attack modules. However, its privilege escalation analysis is limited to direct, 1-2 step escalations without deep graph traversal.

**CloudSpider** combines both approaches: graph-based transitive path discovery with real action execution, interactive visualization, and encrypted state management.

---

## Literature and Product Research

- [Paper Review: Detecting Multi‐Step IAM Attacks in AWS Environments via Model Checking](https://github.com/bahadirkuscan/CloudSpider/wiki/Paper-Review:-Detecting-Multi%E2%80%90Step-IAM-Attacks-in-AWS-Environments-via-Model-Checking)
- [Product Review: PMapper (Principal Mapper)](https://github.com/bahadirkuscan/CloudSpider/wiki/Product-Review:-PMapper-(Principal-Mapper))
- [Product Review: Pacu](https://github.com/bahadirkuscan/CloudSpider/wiki/Product-Review:-Pacu)

---

## Wiki Pages

- [Architecture Deep Dive](Architecture-Deep-Dive) — Detailed walkthrough of each pipeline component
- [Authentication and User Management](Authentication-and-User-Management) — Login system, roles, and user administration
- [API Reference](API-Reference) — Flask route and SocketIO event documentation
