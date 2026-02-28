#  CloudSpider: A Graph-Based Framework for Automating Transitive Privilege Escalation Discovery in Multi-Account Cloud Architectures

CloudSpider is a security analysis framework designed to map and identify complex, multi-step attack paths within hyperscale cloud environments. Unlike traditional scanners that identify isolated misconfigurations, CloudSpider models the entire cloud infrastructure as a directed graph to uncover transitive trust vulnerabilities. By programmatically evaluating Identity and Access Management (IAM) policies, cross-account trusts, and service-linked roles, the system identifies how a low-privileged entry point can be chained into a full administrative compromise.

## 📚 Wiki Directory

Navigate through the project documentation here:

* **🏠 Home** (You are here)
* **📖 Literature & Tool Research:** Documentation on academic papers regarding attack paths and analysis of baseline tools like PMapper. *(Coming Soon)*
* **⚙️ Architecture & Logic Core:** Deep dives into the custom-built engine parsing JSON policy documents and simulating provider evaluation algorithms. *(Coming Soon)*
* **🕸️ Graph Construction & Queries:** Neo4j database schemas, nodes, edges, and the Cypher queries used for pathfinding. *(Coming Soon)*
* **🧪 Vulnerable Lab Setup:** Guides for deploying the Terraform-based "Broken-by-Design" environment for testing. *(Coming Soon)*
* **📊 Evaluation & Metrics:** End-to-end MVP demonstrations and accuracy evaluations against complex policy sets. *(Coming Soon)*

---

## Project Overview

In modern enterprise cloud architectures, security is no longer defined by a network perimeter but by a complex web of identities and permissions. The manual audit of these systems is increasingly impossible due to:

* **Permission Complexity:** IAM evaluation logic involves multiple layers (Identity-based, Resource-based, SCPs, and Boundaries) with non-binary outcomes.
* **Transitive Trust:** "Account A" may trust "Account B," which trusts "Account C," allowing attackers to "hop" across these boundaries via role-chaining.
* **Ephemeral Assets:** Serverless functions (Lambdas) and containers introduce temporary credentials that are often over-privileged but overlooked during static audits.

CloudSpider focuses on addressing two specific technical gaps:
* **Cross-Account Transition:** Automating the discovery of "transitive" jumps between different AWS Organizations or Azure Tenants.
* **Condition-Aware Paths:** Treating IAM Condition blocks (e.g., SourceIP or Request Tag) as "weighted edges," identifying paths that are only vulnerable under specific architectural circumstances.

## System Architecture



The project is engineered as a multi-tier data pipeline:

* **I. The Discovery Engine (Ingestion):** Utilizes Cloud Provider SDKs (e.g., Python Boto3) to perform recursive metadata extraction. It captures the state of IAM Principals (Users/Roles), Compute Resources (EC2/Lambda), and Storage (S3/RDS).
* **II. The Policy Evaluator (Logic Core):** A custom-built engine that parses JSON policy documents to resolve the effective permission set by simulating the provider's internal evaluation algorithm.
* **III. The Graph Constructor (Modeling):** Maps the environment into a Neo4j Graph Database. Nodes represent identities, service roles, and high-value resources, while edges represent possible actions (e.g., AssumeRole, PassRole).
* **IV. The Pathfinding Analyst (Offensive Intelligence):** Applies graph traversal algorithms (e.g., Breadth-First Search or Dijkstra's) to identify the shortest path from a "Compromised Node" to a "Crown Jewel" asset.

## Project Deliverables

* **CloudSpider Core:** The Python-based orchestration and analysis engine.
* **Attack-Path Visualizer:** A front-end implementation (using Neo4j Bloom or Cytoscape.js) to demonstrate discovered paths.
* **Vulnerable Lab (IaC):** A set of Terraform scripts that deploy a "Broken-by-Design" environment to validate the tool's effectiveness.
* **Technical Thesis:** A rigorous analysis of the discovered attack vectors and recommended architectural remediations.

## Development Roadmap

* **Milestone 1: Foundation & Selection (Weeks 1-2):** Domain research, target CSP selection, local environment setup, and reviewing academic papers and prior art.
* **Milestone 2: Core Components & MVP Generation (Weeks 3-9):** Writing API integration scripts, extracting metadata, building the basic logic core, writing the Neo4j integration layer, and running the MVP against an initially vulnerable lab.
* **Milestone 3: Deep Dive (Weeks 10-13):** Upgrading the Logic Core for complex privileges, refining graph queries for multi-step escalation paths, expanding the Terraform lab, and developing CLI formatting for actionable output.
* **Milestone 4: Validation & Finalization (Weeks 14-16):** Evaluating tool accuracy against highly restrictive boundary policies, gathering final metrics, drafting the final technical document, and cleaning up the Git repository.

## Contingency Planning

The following fallback strategies are in place for high-risk development areas:

| Risk Area | Associated Phase | Fallback Strategy |
| :--- | :--- | :--- |
| **API Rate Limiting & Extraction Bottlenecks** | Milestone 2 (Weeks 3-4) | Pivot to Offline Parsing: Temporarily abandon live API extraction and manually export the CSP environment state as raw JSON files via the provider's CLI. |
| **IAM Logic Core Overrun** | Milestone 2 (Weeks 5-6) | Scope Down the MVP Logic: Restrict the MVP to evaluating only Identity-based policies and explicit Allow statements, deferring complex resource-based policies. |
| **Custom Infrastructure Delays** | Milestone 2 & 3 (Weeks 9 & 12) | Utilize Pre-built Vulnerable Labs: Abandon custom Terraform scripting and deploy well-established open-source vulnerable environments (e.g., CloudGoat or GCPGoat). |
| **Graph Query Complexity** | Milestone 3 (Weeks 10-11) | Limit the Novelty Scope: Select exactly one advanced vector (e.g., ephemeral compute pivoting) and document the narrowed scope as a focused "deep dive". |
| **High False-Positive Rate** | Phase 4 (Weeks 13-14) | Reframe the Final Report: Shift the narrative to present the tool as an "Architectural Risk Surface Analyzer" rather than a perfect exploit generator. |