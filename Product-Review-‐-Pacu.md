## 1. What This Tool Is

Pacu is an open-source AWS exploitation framework maintained by Rhino Security Labs. It is designed for offensive security testing (penetration testing and red teaming) against cloud environments.

Unlike auditing tools that only passively identify misconfigurations, Pacu is an active exploitation framework. It allows attackers (and defenders simulating attacks) to chain vulnerabilities, extract data, backdoor accounts, and execute privilege escalation paths directly against the AWS APIs.

## 2. Repository Layout and Architecture

Pacu has a highly modular architecture relying on a core engine and standalone plugin modules:

### Core Package Layers
- `pacu/core/`: The underlying framework engine. Handles session management, database migrations/models (`models.py`), utility functions (`lib.py`), and foundational data structures.
- `pacu/modules/`: The plugin directory. Every attack or enumeration technique is encapsulated in a dedicated directory with a `main.py` entry point (e.g., `iam__enum_permissions`, `iam__privesc_scan`).
- `pacu/utils.py`: Shared utilities, including database connection handlers and signal interruption catching.

### Important Root Files
- `main.py`: The primary interactive CLI engine. Handles the REPL interface, command parsing, and AWS key injection.
- `setup_database.py`: Initializes the SQLite database that persists state across sessions.

## 3. Core Domain Model

Unlike PMapper which models the account as an in-memory Graph, Pacu acts as a stateful red-team toolkit using an internal SQLite database heavily heavily via SQLAlchemy.

### Main Objects
- `PacuSession`: A persistent state container for an ongoing engagement. Stores enumerated data (like VPCs, IAM users, groups, S3 buckets) so that subsequent modules do not need to repeat heavy API calls.
- `AWSKey`: Represents compromised or assumed AWS credentials attached to a session, allowing operators to easily swap between identities.
- `Module`: A standard interface required for all plugins (requires a `module_info` dictionary and a `main()` function) that interacts with the `PacuSession` state.

### Data Lifecycle
1. The operator starts a `PacuSession` and populates it with starting AWS credentials.
2. Enumeration modules (e.g., `iam__enum_permissions`) poll AWS APIs and write findings (like IAM policies) into the SQLite DB.
3. Exploitation modules read this local database to determine available attack surfaces without making highly noisy repetitive API calls.
4. Exploitation modules execute actions and optionally update the database with new obtained credentials or discovered resources.

## 4. End-to-End Flow

### 4.1 Execution Flow
1. An operator launches `main.py` and enters the interactive Pacu terminal.
2. `aws` CLI commands can be routed transparently, but typical usage involves running `exec <module_name>`.
3. The framework dynamic-loads the targeted module's `main.py`.
4. The module uses `boto3` (configured under the hood with the session's active `AWSKey`) to execute its specific technique.
5. Command outputs are logged to `cmd_log.txt` under the session directory for auditing or reporting.

## 5. Deep Dive: `iam__privesc_scan`

The `iam__privesc_scan` module is one of Pacu’s flagship components. While PMapper looks for lateral movement and pivot paths by constructing a complex graph of the environment, `iam__privesc_scan` checks directly against a known checklist of deterministic, single-step and two-step IAM privilege escalation vectors.

### How it Works
1. **Prerequisite Data Gathering:** It requires knowledge of the target principal's permissions. This is usually fetched by previously running `iam__enum_permissions`.
2. **Offline vs Online Mode:** 
   - *Online:* The module actively uses the current AWS keys to query the IAM API for attached policies to see if it can escalate the current identity.
   - *Offline:* It consumes previously enumerated IAM policies from the local Pacu database, making it stealthy.
3. **Escalation Path Detection:** The module evaluates the user's effective permissions against ~21+ established IAM privilege escalation methods (originally mapped by Spencer Gietzen). 

### Key Privilege Escalation Vectors Checked
The module groups vulnerability checks by the specific API actions that enable them:
- **Direct IAM Modifications:** Examples include `iam:CreatePolicyVersion`, `iam:SetDefaultPolicyVersion`, `iam:PutUserPolicy`, `iam:AttachUserPolicy$. If a user can update their own policy, they can grant themselves `AdministratorAccess`.
- **PassRole + Compute Substitution:** Checks for combinations like `iam:PassRole` *plus* `ec2:RunInstances`, or `lambda:CreateFunction` *plus* `lambda:InvokeFunction`. This allows passing an admin role to a resource the user controls, which then executes code on the user's behalf.
- **Login Profile / Key Generation:** Checks `iam:UpdateLoginProfile` or `iam:CreateAccessKey` to allow an attacker to hijack another user's credentials natively.

### Execution & Exploitation
If `iam__privesc_scan` identifies a valid path, it does not just report it. It will prompt the operator offering to **automatically execute the exploit**. For example, if `iam:CreatePolicyVersion` is available, the module will construct a malicious JSON policy granting `*:*` and inject it into the AWS environment, instantly upgrading the active context to Administrator.

### PMapper vs Pacu Privilege Escalation
- **PMapper:** Better at finding *lateral* and *multi-hop* trust relationships (User A -> Assumes Role B -> Passes Role C to EC2). PMapper is purely analytical and does not exploit.
- **Pacu (`iam__privesc_scan`):** Better at rapid, direct escalation and actual real-world **weaponization**. It is highly deterministic for 1-step/2-step paths but lacks the deep graph traversal needed to find 5-step organizational pivot paths.

## 6. Design Decisions and Trade-offs

### Positive Decisions
- **Unified SQLite State:** Passing context through a database instead of memory means an attacker can close the tool, return tomorrow, and resume the engagement exactly where they left off.
- **Offensive Focus:** Modules automate the boring parts of exploitation (e.g., packing a ZIP payload for Lambda PassRole abuse).
- **Loose Coupling:** New modules can be dropped into the `modules/` folder without needing to recompile or heavily integrate with the core framework.

### Trade-offs and Consequences
- **Stealth and Noise:** Active exploitation using modules like `iam__privesc_scan` creates significant CloudTrail noise. 
- **Stale Data:** The reliance on the SQLite database can mean that if the AWS environment changes, Pacu might be operating on stale assumptions until an enumeration module is re-run.
- **Complex Dependency Management:** Because each module effectively acts as its own script, dependency management across dozens of offensive techniques can get messy (though recently addressed with Poetry/Pipenv setups in the community).

## 7. Utilization Guide

Primary usage patterns for an assessment:
1. Compromise an initial set of AWS access keys and `set_keys` in Pacu.
2. Run enumeration (e.g., `iam__enum_permissions`, `iam__enum_users`).
3. Run `iam__privesc_scan` to hunt for immediate administrative escalation paths.
4. Execute identified paths to gain full control.
5. Deploy persistence mechanisms using backdooring modules (e.g., `iam__backdoor_users_keys`).
6. Enumerate and exfiltrate data from specific services (S3, RDS, DynamoDB).

## 8. Risks and Improvement Opportunities

High-impact opportunities:
- **Integration with Graph Tools:** Feeding CloudSpider's advanced graph analysis into Pacu's exploitation engine would create a highly lethal combination, allowing Pacu to auto-exploit 5-hop graph paths.
- **Better Condition Block Handling:** Like many tools, Pacu can struggle with highly complex IAM condition keys (e.g., `aws:SourceIp` or `StringNotLike`).
- **OpSec Guardrails:** Adding features to dry-run or warn the user about exactly which CloudTrail events an exploitation module will generate before it fires.

## 9. Final Assessment

Pacu is the industry-standard offensive toolkit for AWS. Its `iam__privesc_scan` module is practically required running for any red team engagement in AWS, as it replaces hours of tedious manual JSON policy reading with instantaneous, push-button exploitation of known IAM design flaws. While it lacks the deep visual pathing of PMapper, its ability to persistently hold state, quickly pivot, and actively exploit makes it highly complementary to graphing tools.
