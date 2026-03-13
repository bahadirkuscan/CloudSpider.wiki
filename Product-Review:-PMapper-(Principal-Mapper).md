## 1. What This Tool Is

Principal Mapper (PMapper) is an AWS IAM security analysis tool that models principals and access pivots as a directed graph.

- Nodes: IAM users and roles.
- Edges: ways one principal can pivot into another (for example through STS, EC2, Lambda, CloudFormation, and other services).
- Graph goal: expose privilege-escalation and lateral-movement paths that are hard to see by static policy reading.

The tool is designed for audit-style analysis and attack-path discovery, not for real-time authorization enforcement.

## 2. Repository Layout and Architecture

### Core Package Layers

- `principalmapper/common/`: shared data models and graph persistence.
- `principalmapper/graphing/`: account collection and edge inference from AWS APIs.
- `principalmapper/querying/`: policy simulation and graph traversal queries.
- `principalmapper/analysis/`: risk finding generation and reporting.
- `principalmapper/visualizing/`: Graphviz and GraphML output.
- `principalmapper/util/`: utility helpers (ARN parsing, storage paths, botocore helpers).

### Important Root Files

- `pmapper.py`: lightweight entry wrapper.
- `principalmapper/__main__.py`: primary CLI entrypoint and command dispatch.
- `requirements.txt` and `setup.py`: packaging/dependency definitions.
- `required-permissions.json`: IAM permissions required to gather data.

## 3. Core Domain Model

### Main Objects

- `Node` (`principalmapper/common/nodes.py`): IAM user/role, attached policies, group memberships, trust policy (role), credentials/MFA/admin metadata.
- `Edge` (`principalmapper/common/edges.py`): directed relationship between source and destination principal, including reason and short reason.
- `Policy` (`principalmapper/common/policies.py`): policy document container and metadata.
- `Group` (`principalmapper/common/groups.py`): IAM group and members.
- `Graph` (`principalmapper/common/graphs.py`): account snapshot containing nodes, edges, groups, and policies, with JSON storage/load support.
- `OrganizationTree` (`principalmapper/common/org_trees.py`): organization hierarchy and SCP context.

### Data Lifecycle

1. Gather account authorization details from AWS APIs.
2. Build node/group/policy objects.
3. Detect admin principals.
4. Infer edges through service-specific checkers.
5. Store as graph JSON.
6. Reload graph for querying, analysis, and visualization.

## 4. End-to-End Flow

## 4.1 Graph Creation Flow

Typical command path:

1. `__main__.py` parses args and dispatches to `graph` CLI handler.
2. `graph_actions.create_new_graph()` calls `graphing/gathering.py:create_graph()`.
3. `create_graph()`:
   - Resolves account identity via STS.
   - Calls IAM `GetAccountAuthorizationDetails`.
   - Builds node/group/policy objects.
   - Runs admin detection.
   - Calls `edge_identification.obtain_edges()` to run service checkers.
   - Collects resource policies for selected services (S3, SNS, SQS, KMS, Secrets Manager).
4. Graph is serialized under platform-specific storage root via `Graph.store_graph_as_json()`.

## 4.2 Query Flow

1. CLI loads stored graph for an account.
2. Query parser routes to direct query or preset.
3. Authorization check runs in two stages:
   - local principal policy simulation
   - graph traversal across reachable nodes (BFS)
4. First path that proves authorization is returned as `QueryResult`.

## 4.3 Analysis Flow

1. `analysis` CLI builds a `Report`.
2. `find_risks.py` generates findings such as:
   - privilege escalation paths
   - admins without MFA
   - overprivileged service roles
   - circular access relationships
3. Results output as text/markdown-like output or JSON.

## 4.4 Visualization Flow

1. `visualizing/graph_writer.py` dispatches by requested output format.
2. Graph rendered to:
   - Graphviz DOT for diagrams.
   - GraphML for interoperability.

## 5. How Edge Inference Works

`graphing/edge_identification.py` coordinates service checkers using a mapping of service name to checker class.

Service checkers include:

- STS (`sts_edges.py`): trust-policy-based AssumeRole pivots.
- IAM (`iam_edges.py`): account-level privilege escalation primitives.
- EC2 (`ec2_edges.py`): instance profile and PassRole plus launch permissions.
- Lambda (`lambda_edges.py`): execution role abuse via function create/update paths.
- CloudFormation (`cloudformation_edges.py`): stack role abuse via create/update operations.
- Auto Scaling (`autoscaling_edges.py`): launch configuration/profile pivots.
- CodeBuild (`codebuild_edges.py`): build project role pivots.
- SageMaker (`sagemaker_edges.py`): execution-role pivots.
- SSM (`ssm_edges.py`): session/command mediated pivots.
- Cross-account (`cross_account_edges.py`): role trust across account boundaries.

A checker generally verifies the principal can perform required API actions and, where applicable, pass/assume a role that results in privilege transition.

## 6. Authorization Simulation and Query Decisions

Core implementation is in `querying/local_policy_simulation.py` and `querying/query_interface.py`.

What it does well:

- wildcard action/resource matching
- condition operator handling (string, numeric, date, IP, ARN, bool variants)
- practical evaluation paths for IAM policies and selected resource policies
- MFA-aware helper paths

Notable behavior decisions:

- Querying is path-oriented and returns a valid chain, not all possible chains.
- BFS in `query_utils.get_search_list()` avoids revisiting nodes to prevent loops.
- Admin nodes are treated as high-privilege shortcuts in many query contexts.

## 7. Test Suite Review

Test coverage is broadest in authorization simulation and graph behavior:

- `test_local_policy_sim.py`: condition/action/resource evaluation coverage.
- `test_local_querying.py`: local authorization and traversal behavior.
- `test_edge_identification.py`: edge generation behavior using prepared test graphs.
- `test_cross_account_checks.py`: cross-account pivot checks.
- `test_resource_policy_evaluation.py`: trust/resource policy evaluation.
- `test_org_trees.py`: org and SCP-related structures.
- `test_permissions_boundaries.py`: boundary interaction logic.
- `test_constructors.py`, `test_graph_checking.py`: object and persistence correctness.

Coverage gaps to keep in mind:

- limited tests for visualization writers
- limited direct tests for analysis findings behavior
- sparse integration-level CLI tests
- many tests rely on static fixture graphs instead of live-account variance


## 8. Design Decisions and Trade-offs

### Positive Decisions

- Strong separation of concerns across packages.
- EdgeChecker abstraction makes service pivot logic modular.
- Graph snapshot model supports repeatable offline analysis.
- Multiple interfaces: CLI, library usage, and visualization output.

### Trade-offs and Consequences

- Snapshot staleness: analysis quality depends on graph freshness.
- Some IAM simulation simplifications can produce false positives/negatives in niche conditions.
- Selected resource-policy coverage means some cross-service paths are intentionally out-of-scope.
- Cross-account analysis exists but is not always part of single-account default workflows.

## 9. Utilization Guide

Primary usage patterns:

1. Create graph for account/profile.
2. Run preset queries (especially privilege escalation and connectivity).
3. Run full analysis report.
4. Visualize graph for stakeholder communication.
5. Optionally compare or connect account graphs for cross-account pathways.

Best operational practice:

- regenerate graphs on a schedule (for example daily/weekly)
- run analysis after major IAM/role deployment changes
- review both query outputs and risk findings; each catches different classes of issues

## 10. Risks and Improvement Opportunities

High-impact opportunities:

- Add explicit and documented graph-refresh guidance or auto-refresh metadata checks.
- Expand resource policy ingestion to additional services.
- Improve performance for repeated BFS-heavy query sessions (caching reachability).



## 11. Final Assessment

PMapper is architecturally mature, practical, and highly useful for AWS IAM attack-path analysis. Its core graph/query foundations are strong, and its modular checker design is a good long-term decision. The main constraints are around snapshot freshness, selected policy-simulation limits, and uneven test depth in some modules. With regular graph refresh and disciplined usage, it is a strong security-review instrument for IAM posture analysis.
