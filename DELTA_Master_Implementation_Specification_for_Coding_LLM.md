# DELTA --- Enterprise Engineering & Change Intelligence Platform

> **Product vision:** One secure enterprise platform that connects
> business requirements, APIs, source code, applications, dependencies,
> tests, incidents, security findings and releases --- so teams can
> understand what changed, what is affected, what needs attention, and
> how to verify the outcome.
>
> **Tagline:** Understand. Connect. Analyze. Resolve. Govern. Improve.

------------------------------------------------------------------------

## 1. Instructions for the AI coding assistant

This README is the product and implementation specification for evolving
the existing DELTA codebase. Treat it as the source of product intent,
but **do not blindly rewrite the existing application**.

### Before changing code

1.  Inspect the entire repository and identify the existing frontend,
    backend, runtime, build system, database, authentication, tests,
    deployment configuration and current DELTA functionality.
2.  Read the existing README, architecture notes, API contracts,
    database migrations, coding conventions and environment
    configuration.
3.  Produce a concise current-state assessment:
    -   Existing features that already work.
    -   Partially implemented features.
    -   Missing capabilities.
    -   Existing architecture and dependencies.
    -   Security risks and technical debt.
    -   Recommended implementation sequence.
4.  Preserve working functionality and existing user workflows. Prefer
    incremental, backward-compatible changes.
5.  Do not replace the stack or introduce microservices, message
    brokers, vector databases, Kubernetes or other infrastructure
    without demonstrating a concrete need.
6.  Do not invent enterprise credentials, endpoints, repository access,
    integrations or internal policies. Use configuration interfaces,
    adapters and clearly marked placeholders.
7.  Implement in small, testable increments. Add migrations, tests,
    documentation and observability with each feature.
8.  If a requirement depends on an unavailable enterprise system,
    implement a clean adapter/interface and a mock or local development
    implementation. Clearly label the integration as not connected.
9.  Never claim a feature is complete unless its implementation and
    tests demonstrate it.
10. At the end of each implementation phase, report changed files,
    migrations, tests run, security implications, configuration required
    and remaining work.

### Non-negotiable implementation rule

**Confidential information must never be sent to an LLM.** This is
stricter than ordinary prompt sanitization. Follow Section 4. If the
current architecture cannot enforce this at the network and service
boundary, build that enforcement before adding LLM features.

------------------------------------------------------------------------

## 2. Product goals

DELTA must become a modular, enterprise-ready engineering intelligence
platform, not merely a Swagger diff screen or a general-purpose chatbot.

### Core outcomes

-   Detect and explain API, code, dependency, configuration and
    requirement changes.
-   Connect changes to affected applications, services, teams, owners,
    tests and releases.
-   Help API producers publish safer contracts.
-   Help API consumers understand and migrate from API changes.
-   Help developers understand unfamiliar and legacy codebases.
-   Help QA identify and validate relevant regression tests.
-   Help product owners trace requirements to implementation and
    delivery.
-   Help security and architecture teams govern engineering standards
    and remediation.
-   Help engineering leadership understand portfolio-level risk, quality
    and delivery health.
-   Keep confidential workloads useful even when the enterprise LLM is
    unavailable.

### Product principles

1.  **Evidence first:** Every finding should link to the source
    artifact, version, file, symbol, rule or observation that supports
    it.
2.  **Deterministic by default:** Use parsers, rules, graph traversal,
    static analysis and reproducible algorithms for factual analysis.
3.  **LLM optional:** The platform must not depend on an LLM for core
    comparison, indexing, security checks or impact calculations.
4.  **Confidentiality by architecture:** No confidential source data or
    confidential-derived context is sent to an LLM.
5.  **Human approval for consequential actions:** No autonomous
    production changes, access grants, merges or release approvals.
6.  **Explain uncertainty:** Distinguish confirmed facts, inferred
    relationships and unknowns.
7.  **Enterprise integration, not enterprise assumptions:** Integrations
    must be permissioned, configurable and independently testable.
8.  **Incremental delivery:** Start with API and code intelligence, then
    expand using shared platform foundations.

------------------------------------------------------------------------

## 3. Users and problems DELTA serves

  -----------------------------------------------------------------------
  User / team             Problems to solve       DELTA outcomes
  ----------------------- ----------------------- -----------------------
  API consumer            Contract changes,       Breaking-change
                          unknown impact,         analysis, consumer
                          migration effort        discovery, migration
                                                  guidance, test
                                                  recommendations

  API producer            Unsafe contracts, poor  Contract validation,
                          documentation, consumer compatibility checks,
                          disruption              implementation drift,
                                                  release readiness

  Developer               Unfamiliar code,        Code understanding,
                          complex changes,        semantic comparison,
                          debugging and           dependency maps,
                          dependencies            evidence-backed
                                                  investigation

  QA / test engineering   Unclear regression      Change-to-test mapping,
                          scope, missing tests,   test suggestions,
                          flaky failures          failure correlation,
                                                  coverage gaps

  Product owner / BA      Requirements            Requirement quality,
                          disconnected from       traceability, change
                          implementation          impact and delivery
                                                  status

  Security team           Findings without        Vulnerability mapping,
                          ownership or            ownership, policy
                          remediation context     checks, audit evidence

  Architecture team       Architecture drift and  Dependency analysis,
                          inconsistent standards  standards checks,
                                                  technical debt and
                                                  lifecycle views

  SRE / operations        Incidents difficult to  Logs/metrics/traces
                          correlate with changes  integration, deployment
                                                  correlation and
                                                  investigation evidence

  Engineering manager     Fragmented delivery and Team, application and
                          risk information        release-level
                                                  dashboards

  Enterprise leadership   Portfolio risk,         Portfolio health,
                          technology sprawl and   critical dependencies,
                          investment decisions    technical debt and
                                                  modernisation insights

  Documentation / support Technical changes hard  Approved-content
  / marketing             to communicate          documentation, FAQs and
                                                  release communication
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Security, privacy and enterprise LLM boundary

This section overrides any feature request that conflicts with it.

### 4.1 Strict confidentiality rule

The following must remain inside the approved confidential data plane:

-   Internal Swagger/OpenAPI specifications and API schemas.
-   Source code, repository contents, commit diffs and code indexes.
-   Customer, employee, account or transaction information.
-   Internal business requirements, designs and architecture documents.
-   Internal logs, traces, incident records and operational data.
-   Confidential findings, reports, recommendations and metadata.
-   Prompts, chat history, embeddings, summaries or other derived
    context based on confidential sources.
-   Any tokenized, masked, redacted or pseudonymized representation of
    the above.

**Do not send any of the above to Tachyon or another LLM.** Replacing
names with tokens, masking fields, summarizing, chunking or embedding
does not make confidential-derived information safe for LLM
transmission.

### 4.2 Two-plane architecture

**Confidential Data Plane**

-   Secure upload and source connectors.
-   Parsers, AST analysis, API diff and policy engines.
-   Local search and indexing.
-   Dependency and knowledge graph.
-   Confidential findings, reports and chat history.
-   Local deterministic Q&A and evidence retrieval.
-   Audit, access control, retention and encryption.

**Approved AI Plane**

-   Enterprise LLM access only for explicitly approved non-confidential
    use cases.
-   Generic engineering explanations.
-   Public documentation.
-   Synthetic examples created independently of confidential inputs.
-   Approved non-confidential content.
-   No direct access to confidential databases, object storage, indexes,
    logs or repositories.

A synthetic example must not be copied, transformed or derived from
confidential source material. If its provenance is uncertain, do not
send it to the LLM.

### 4.3 Fail-closed enforcement

-   Default every project and source to a restrictive classification
    until policy assigns a permitted classification.
-   A policy engine determines LLM eligibility; users cannot override
    it.
-   Confidential projects have no LLM route.
-   If classification, policy, inspection, release gateway or network
    enforcement is unavailable, block the LLM request.
-   Do not provide a bypass or fallback that sends the payload directly
    to Tachyon.
-   Enforce egress restrictions at network/proxy level, not only in
    application code.
-   Allowlist the exact approved AI endpoint and payload types.
-   Record metadata about policy decisions without recording
    confidential payloads.
-   Do not log raw confidential prompts, code, source documents or LLM
    payloads in application logs, telemetry, analytics or error traces.
-   Test actual outbound network traffic to verify the boundary.

### 4.4 LLM integration controls

-   Implement an isolated `ApprovedAIProvider` interface and an AI
    gateway.
-   The gateway accepts only explicitly approved non-confidential
    payload types.
-   It must not accept arbitrary project context, source files,
    repository search results or confidential findings.
-   Do not make the LLM responsible for security classification or
    deciding whether it may receive data.
-   Treat all LLM output as untrusted. Validate, constrain and review it
    before use.
-   Keep AI execution metadata and approval records auditable.
-   The application must work when Tachyon is unavailable.

### 4.5 Enterprise security baseline

Implement or integrate, subject to enterprise standards:

-   SSO / OIDC / SAML through approved identity provider.
-   RBAC and project/application-level authorization.
-   Least privilege and service-to-service identity.
-   Encryption in transit and at rest.
-   Secrets manager; never commit credentials.
-   Audit events for access, uploads, analysis, exports and
    administrative actions.
-   Data retention and deletion policies.
-   Secure file validation, malware scanning and archive inspection.
-   ZIP path traversal and symlink protection.
-   External reference / SSRF protection for OpenAPI `$ref` resolution.
-   Sandboxed code analysis workers with no unnecessary network access.
-   Rate limits, upload limits and resource quotas.
-   Dependency and container scanning.
-   Threat modelling and security testing.

Map classification labels to the organisation's actual information
classification policy. Do not assume labels or retention periods.

------------------------------------------------------------------------

## 5. Product capability map

DELTA should be organised into cohesive modules sharing common identity,
project, evidence, catalog, graph, policy and audit services.

### 5.1 API Intelligence Hub

**Purpose:** Understand API contracts and their evolution.

Features: - Upload OpenAPI/Swagger JSON and YAML. - Support Swagger 2.0
and OpenAPI 3.x with version-aware parsing. - Store immutable API
versions, checksums, metadata and provenance. - Compare any two selected
versions. - Detect endpoint, method, parameter, request body, response,
schema, enum, required-field, authentication and error-contract
changes. - Classify changes as breaking, potentially breaking,
non-breaking or informational using configurable rules. - Validate
syntax, references, naming, documentation and enterprise API
standards. - Detect deprecated operations and fields. - Generate
structured change reports and changelogs. - Compare API contract
versions with implementation evidence where source code is available. -
Support reusable API design rules and organisation-specific policies.

Outputs: - Machine-readable findings. - Human-readable producer and
consumer reports. - Evidence references to JSON/YAML paths and version
IDs. - Compatibility assessment with confidence and rule explanation.

Acceptance criteria: - Same inputs and rule version produce reproducible
findings. - Every finding identifies both source versions and the
relevant JSON/YAML location. - Unresolved references and unsupported
specification features are reported, not silently ignored.

### 5.2 Code Intelligence Hub

**Purpose:** Understand codebase structure and changes.

Initial priority: Java and Spring Boot, while designing language
adapters for future languages.

Features: - Upload source snapshots securely (e.g. ZIP) for initial
release. - Design a `CodebaseSourceProvider` abstraction for later
GitHub Enterprise, GitLab, Bitbucket or other approved repository
integrations. - Compare snapshots, branches, tags or commits when source
access is available. - Git diff plus AST/symbol-level comparison. -
Detect added, removed and modified classes, methods, fields, interfaces
and configuration. - Identify method signature and behavior-related
structural changes. - Build class, method, import, call and dependency
relationships where static analysis can establish them. - Map Spring
controllers, routes, services, repositories, DTOs, configuration and
exception handlers. - Identify likely call paths and affected symbols. -
Explain code using local symbol search and source evidence. - Detect
duplicated logic, dead code candidates and architecture rule
violations. - Analyse Maven and Gradle dependencies, direct and
transitive versions, upgrades and conflicts. - Detect outdated or
end-of-life dependencies using approved vulnerability/advisory
sources. - Identify potential secrets and insecure patterns using
approved local scanners. - Track technical debt candidates and evidence.

Important limitations: - Static analysis cannot prove all runtime
behavior, reflection-based relationships or dynamic configuration. -
Clearly label inferred call paths and incomplete analysis. - Do not
claim that every consumer or call site has been found unless coverage
supports that claim.

Acceptance criteria: - Findings link to exact file and line/symbol
locations where available. - The user can compare two immutable
snapshots. - Large repositories are processed asynchronously with
progress and recoverable job state. - Analysis workers are
resource-limited and isolated.

### 5.3 Enterprise Application & Service Registry

**Purpose:** Establish a reliable inventory of what the organisation
runs and who owns it.

Entities: - Business domains. - Applications. - Services and
microservices. - APIs and API versions. - Repositories and codebase
snapshots. - Databases, queues and external systems. - Environments and
deployments. - Teams, owners and support groups. - Business criticality
and lifecycle status.

Features: - Application/service profiles. - Ownership and escalation
contacts. - Technology stack and lifecycle metadata. - Links to
repositories, APIs, deployment pipelines and documentation. -
Upstream/downstream dependencies. - Ownership gaps and stale metadata
detection. - Search and discovery by name, domain, technology, owner or
capability.

Do not fabricate ownership or dependencies. Track source, freshness and
verification status.

### 5.4 Enterprise Knowledge Graph & Impact Intelligence

**Purpose:** Connect the organisation's engineering artifacts.

Graph relationships may include: - Requirement → feature → API →
operation → implementation. - Application → service → API → consumer. -
Repository → snapshot → file → class → method. - Code change → affected
symbol → dependent service. - API change → consumer application → owner
→ test. - Vulnerability → package → application → remediation task. -
Deployment → code version → service → incident. - Test case →
requirement / API / code area. - Release → change → approval →
verification evidence.

Features: - Search and navigate relationships. - Explain why an
application is considered impacted. - Show confirmed versus inferred
links. - Record provenance, confidence, timestamp and source version for
each relationship. - Detect missing owners, missing links and stale
graph data. - Calculate impact scope with configurable traversal
rules. - Provide graph views and evidence drill-down.

Implementation: - Start with relational tables and indexed relationships
in the existing database. - Introduce a dedicated graph database only if
scale and query patterns justify it. - Do not require a graph database
for the first release.

### 5.5 API Consumer Studio

Features: - Discover APIs and approved documentation. - Generate
integration guides from approved contract data locally. - Show
authentication, parameters, request/response examples and error
contracts. - Compare API versions and identify consumer impact. - Map
consumers from registered repositories and declared dependencies. -
Identify affected files, classes and tests where evidence exists. -
Generate migration plans and sample code suggestions. - Generate test
scenarios. - Track consumer migration status and outstanding risks.

### 5.6 API Producer Studio

Features: - Contract quality and standards review. - Compatibility
assessment before publishing. - Documentation completeness checks. -
Contract-versus-implementation drift analysis. - Consumer impact
report. - Versioning and deprecation policy checks. - Release readiness
checklist. - Changelog generation from structured findings. - Consumer
notification through approved integrations.

### 5.7 Test & Quality Intelligence

Features: - Map changed code/API elements to related tests. - Identify
potential regression scope. - Detect test coverage gaps. - Suggest test
scenarios and test data structures. - Generate draft unit, integration
and API tests where supported. - Integrate with approved test systems
and CI pipelines. - Correlate failures with recent code/configuration
changes. - Identify flaky-test candidates using historical evidence. -
Track test execution and verification status.

Generated tests must be reviewed and executed in an approved test
environment. Do not claim generated tests pass until a real execution
result is received.

### 5.8 Security & Risk Intelligence

Features: - Integrate approved SAST, SCA, secret scanning and container
scanning systems. - Ingest findings and preserve original scanner
evidence. - Map vulnerabilities to packages, repositories, applications
and owners. - Track severity, exploitability metadata when supplied,
remediation status and exceptions. - Identify outdated dependencies and
policy violations. - Track remediation SLAs as configured by the
organisation. - Produce audit-ready evidence and reports. - Correlate
security findings with releases and changes.

Do not replace established security scanners with LLM guesses.

### 5.9 Incident & Observability Intelligence

Features: - Integrate approved logging, metrics, tracing, alerting and
incident platforms. - Correlate incidents with deployments and recent
changes. - Identify services and dependencies potentially involved. -
Search relevant logs/traces within the authorised environment. - Detect
recurring patterns and related historical incidents. - Suggest
investigation paths with evidence. - Link incidents to defects, code
changes, owners and tests. - Track post-incident actions and
verification.

Root-cause statements must be evidence-based and express uncertainty. Do
not infer runtime facts from source code alone.

### 5.10 Product & Requirements Intelligence

Features: - Import approved requirements, epics, stories and acceptance
criteria. - Detect ambiguous, incomplete or conflicting requirements
using deterministic checks and approved local analysis. - Link
requirements to APIs, services, code areas and tests. - Show the impact
of requirement changes. - Track implementation and test traceability. -
Identify requirements with no linked implementation or verification
evidence. - Draft acceptance criteria and test scenarios for human
review. - Provide product delivery risk views.

### 5.11 Architecture & Technical Debt Intelligence

Features: - Configurable architecture rules and boundaries. - Layering
and dependency direction checks. - Circular dependency detection. -
Service coupling and dependency concentration views. - Technology and
framework lifecycle inventory. - Technical debt candidates with evidence
and estimated remediation scope. - Reusable component discovery. -
Architecture drift between intended and observed structures. -
Modernisation opportunity reports.

### 5.12 Change & Release Intelligence

Features: - Unified change record linking source versions, API versions,
requirements, tests, risks and deployments. - Change impact
assessment. - Release readiness checklist and evidence. -
Dependency-aware release sequencing. - Required approvals and
sign-offs. - Rollback planning metadata. - Outstanding risk and
exception tracking. - Release notes from approved non-confidential
content. - Post-release verification and outcome tracking.

DELTA may recommend readiness, but it must not independently approve or
deploy production changes.

### 5.13 Developer Self-Service & Knowledge Portal

Features: - Search applications, services, APIs, owners and approved
documentation. - Developer onboarding guides. - Approved project and
service templates. - Reusable libraries and components catalog. - Access
request workflow integrated with enterprise IAM. - Local codebase
exploration and evidence-based explanations. - Standards, examples and
engineering playbooks.

### 5.14 Enterprise Portfolio Intelligence

Features: - Application and service portfolio dashboards. - Critical
dependency and concentration risk. - Technical debt distribution. -
Vulnerability and remediation trends. - API quality and compatibility
trends. - Test and release health. - Ownership and documentation
coverage. - Modernisation and end-of-life technology views. -
Configurable metrics by business domain, portfolio and team.

Avoid simplistic individual developer productivity rankings. Use
team/process metrics responsibly and with organisational agreement.

### 5.15 Workflow & Automation Intelligence

Features: - Create remediation tasks from reviewed findings. - Route
tasks to verified owners. - Approval workflows for consequential
actions. - Notifications and escalation policies. - Integrate with
approved issue trackers and work-management systems. - Track task status
back into DELTA. - Trigger approved CI/test workflows. - Maintain an
audit trail of requested, approved, executed and failed actions.

All external actions must use permission-scoped connectors and explicit
authorization. No automatic production changes, access grants, merges or
release approvals.

### 5.16 Documentation & Communication Intelligence

Features: - Generate technical documentation from approved source
material. - Generate release notes and FAQs from approved
non-confidential material. - Produce consumer migration announcements. -
Keep documentation linked to source versions. - Detect documentation
drift. - Create support knowledge articles from approved, reviewed
content.

Confidential-derived content must not be sent to the LLM. Confidential
reports and documents can be generated locally using deterministic
templates.

------------------------------------------------------------------------

## 6. Core end-to-end workflows

### Workflow A: API change → consumer impact → verified migration

1.  Producer uploads a new API contract.
2.  DELTA stores an immutable version and checksum.
3.  API engine compares it with the selected baseline.
4.  Findings are classified with rule IDs and evidence.
5.  Impact engine searches registered consumer applications and codebase
    indexes.
6.  DELTA identifies confirmed and possible affected consumers, files,
    symbols, owners and tests.
7.  Consumer and producer reports are created.
8.  Migration plan and test suggestions are generated locally.
9.  Teams review and approve work.
10. Changes are implemented through existing development processes.
11. CI and tests provide actual verification results.
12. DELTA updates migration and release status.

### Workflow B: Code change → impact → regression scope

1.  User selects two commits, branches or uploaded snapshots.
2.  Code workers compare Git and AST/symbol structures.
3.  DELTA identifies changed files, symbols and dependencies.
4.  Knowledge graph identifies potentially affected APIs, services and
    tests.
5.  Test intelligence recommends regression scope.
6.  CI/test integrations return execution evidence.
7.  DELTA records verified and unresolved findings.

### Workflow C: Production incident → change correlation

1.  An authorised incident or alert is ingested.
2.  DELTA identifies the affected service and time window.
3.  It correlates approved deployment, trace, log and change metadata.
4.  It lists evidence-backed candidate changes and related dependencies.
5.  Engineers investigate and record the confirmed cause.
6.  DELTA links remediation, tests and post-incident actions.

### Workflow D: Requirement change → delivery impact

1.  A requirement or acceptance criterion changes.
2.  DELTA identifies linked features, APIs, services, code and tests.
3.  Missing traceability and potential impacts are shown.
4.  Product and engineering owners review the impact.
5.  Work items and tests are linked.
6.  Delivery status and verification evidence are updated.

### Workflow E: Security finding → ownership → remediation

1.  Approved scanner finding is ingested.
2.  DELTA maps the package/file to a repository and application.
3.  Verified owner and relevant release are identified.
4.  Remediation task and approval workflow are created.
5.  CI/security scans provide verification.
6.  Exception and audit records are retained according to policy.

------------------------------------------------------------------------

## 7. Architecture guidance

### 7.1 Preferred starting architecture

Use the existing stack where practical. If the codebase does not already
dictate a stack, a reasonable reference architecture is:

-   Frontend: existing React/TypeScript application.
-   Backend: retain existing backend if maintainable; otherwise choose
    one primary service framework (e.g. Spring Boot or FastAPI) rather
    than duplicating business logic.
-   Database: PostgreSQL or existing approved relational database.
-   Object storage: approved encrypted enterprise object storage.
-   Search: relational full-text/search index initially; add a dedicated
    search engine only when needed.
-   Background processing: existing queue/job system; begin with a
    reliable job abstraction.
-   Code analysis: Git tooling, language parsers/AST, Java parser and
    Maven/Gradle analysis.
-   API analysis: OpenAPI/Swagger parsers and deterministic
    compatibility rules.
-   UI: role-based workspaces, project views, evidence drill-down and
    graph visualisations.
-   AI: isolated adapter/gateway to Tachyon for approved
    non-confidential use only.

### 7.2 Logical architecture

``` text
DELTA Web UI
    |
    v
API Gateway / Backend
    |
    +-- Identity, Authorization, Project & Tenant Context
    +-- API Intelligence
    +-- Code Intelligence
    +-- Knowledge Graph / Impact Intelligence
    +-- Test & Quality Intelligence
    +-- Security & Risk Intelligence
    +-- Product / Requirements Intelligence
    +-- Incident / Release Intelligence
    +-- Workflow & Integration Hub
    +-- Audit, Governance & Policy
    |
    +-- Background Job Orchestrator
    |       +-- API parsing/diff workers
    |       +-- Code parsing/indexing workers
    |       +-- Dependency analysis workers
    |       +-- Test/report workers
    |
    +-- Confidential Data Plane
    |       +-- Relational database
    |       +-- Encrypted object storage
    |       +-- Local indexes
    |       +-- Knowledge graph
    |
    +-- Strictly Isolated Approved AI Gateway
            +-- Tachyon adapter
            +-- Approved non-confidential payload policy
```

### 7.3 Architecture decisions

-   Begin as a modular monolith with clear domain boundaries and
    separately sandboxed workers.
-   Extract services only when scale, team ownership, security
    boundaries or deployment needs justify it.
-   Use asynchronous jobs for large uploads, indexing and analysis.
-   Make analysis jobs idempotent and retryable.
-   Store immutable source versions and reproducible analysis metadata.
-   Version APIs, rules and analysis engines.
-   Keep integration adapters separate from domain logic.
-   Treat MCP as an optional tool interface over existing authorised
    backend capabilities, not as the source of business logic.
-   Never allow an LLM or MCP tool to bypass backend authorization.

------------------------------------------------------------------------

## 8. Data model --- initial logical entities

Adapt to the existing schema and naming conventions. Do not create
duplicate tables if equivalent entities already exist.

### Identity and organisation

-   `users`
-   `teams`
-   `team_members`
-   `roles`
-   `permissions`
-   `user_role_assignments`
-   `organisations` or `tenants` if required by deployment model

### Projects and catalog

-   `projects`
-   `project_members`
-   `business_domains`
-   `applications`
-   `services`
-   `service_owners`
-   `environments`
-   `system_components`

### API intelligence

-   `apis`
-   `api_versions`
-   `api_operations`
-   `api_schemas`
-   `api_comparisons`
-   `api_findings`
-   `api_standards`

### Code intelligence

-   `codebases`
-   `codebase_sources`
-   `codebase_snapshots`
-   `repositories`
-   `commits`
-   `code_files`
-   `code_symbols`
-   `code_relationships`
-   `code_analysis_jobs`
-   `code_findings`
-   `dependency_components`

### Traceability and graph

-   `requirements`
-   `artifacts`
-   `artifact_relationships`
-   `api_consumers`
-   `application_dependencies`
-   `ownership_assignments`
-   `evidence_records`

### Quality, security and operations

-   `test_suites`
-   `test_cases`
-   `test_executions`
-   `test_findings`
-   `security_findings`
-   `incidents`
-   `deployments`
-   `releases`
-   `change_records`

### Workflow and governance

-   `work_items`
-   `approval_requests`
-   `approval_decisions`
-   `integration_connections`
-   `integration_sync_jobs`
-   `audit_events`
-   `data_classifications`
-   `policy_decisions`
-   `retention_policies`
-   `security_events`

### AI governance (only for approved non-confidential requests)

-   `ai_execution_metadata`
-   `ai_policy_decisions`
-   `ai_provider_configurations`

Do not store raw confidential prompts or confidential-derived context in
AI tables, logs or telemetry. Confidential local chat history, if
implemented, belongs in the confidential data plane and must never be
forwarded to an LLM.

Every important entity should include appropriate identifiers,
project/tenant scope, timestamps, provenance, status and version fields.
Define foreign keys, indexes, retention and access rules deliberately.

------------------------------------------------------------------------

## 9. Backend API design examples

These are illustrative resource names, not mandates. Follow the existing
API conventions and versioning strategy.

``` text
POST   /api/v1/projects
GET    /api/v1/projects
GET    /api/v1/projects/{projectId}

POST   /api/v1/apis/upload
GET    /api/v1/apis/{apiId}/versions
POST   /api/v1/apis/{apiId}/comparisons
GET    /api/v1/comparisons/{comparisonId}
GET    /api/v1/comparisons/{comparisonId}/findings

POST   /api/v1/codebases/uploads
POST   /api/v1/codebases/{codebaseId}/snapshots
POST   /api/v1/codebases/{codebaseId}/comparisons
GET    /api/v1/code-analysis-jobs/{jobId}

GET    /api/v1/applications
GET    /api/v1/applications/{applicationId}
GET    /api/v1/applications/{applicationId}/dependencies

POST   /api/v1/impact-analyses
GET    /api/v1/impact-analyses/{analysisId}

POST   /api/v1/test-analyses
GET    /api/v1/test-analyses/{analysisId}

GET    /api/v1/requirements
POST   /api/v1/traceability/links

GET    /api/v1/security/findings
GET    /api/v1/incidents
GET    /api/v1/releases

POST   /api/v1/workflows
POST   /api/v1/approvals/{approvalId}/decisions

GET    /api/v1/audit-events
GET    /api/v1/portfolio/overview
```

For long-running tasks: - Return a job ID and accepted status. - Expose
progress, status, timestamps and safe error details. - Support
cancellation where appropriate. - Make retries idempotent. - Do not
expose internal stack traces or confidential payloads in errors.

------------------------------------------------------------------------

## 10. User experience requirements

Create a unified product shell with role-aware workspaces.

### Main navigation

-   Home / My Work
-   Projects
-   API Intelligence
-   Code Intelligence
-   Impact Explorer
-   Application & Service Catalog
-   Testing & Quality
-   Security & Risk
-   Requirements & Traceability
-   Incidents & Releases
-   Workflows & Approvals
-   Enterprise Analytics
-   Administration

### Essential UI patterns

-   Search across authorised projects and catalog entries.
-   Project selector and clear current scope.
-   Upload and source-version selection.
-   Comparison views with old/new values.
-   Findings grouped by severity, category, confidence and status.
-   Evidence panel with file, line, symbol, API path or source version.
-   Dependency graph with confirmed/inferred relationship labels.
-   Job progress and retry state.
-   Export controls governed by authorization and classification.
-   Accessible, responsive UI with useful empty, loading and error
    states.
-   Role-specific dashboards without hiding important risk information.
-   Avoid presenting unsupported AI-generated claims as verified facts.

------------------------------------------------------------------------

## 11. Integrations

Build an adapter framework. Integrate only systems approved and
available in the target enterprise environment.

Potential integration categories: - Source control: GitHub Enterprise,
GitLab, Bitbucket or internal Git. - API contracts: uploaded
OpenAPI/Swagger and approved API registries. - Build/dependencies:
Maven, Gradle and approved artifact repositories. - Work management:
Jira, Azure DevOps or internal ALM. - Testing: approved test management
and execution systems. - CI/CD: approved pipeline systems. - Security:
SAST, SCA, secret scanning and container scanning. - Observability:
approved logging, metrics, tracing and incident tools. - Identity:
enterprise SSO and directory/group services. - Documentation: approved
internal documentation repositories. - Enterprise AI: Tachyon, only for
permitted non-confidential workloads.

For every connector define: - Authentication method and secret
handling. - Minimum required scopes. - Data read/write permissions. -
Project/tenant mapping. - Sync frequency and incremental sync
strategy. - Rate limits, retries and error handling. - Audit events. -
Data classification and retention. - Disconnect and credential
revocation behavior.

Do not assume any named system is already connected or approved.

------------------------------------------------------------------------

## 12. MCP and agent/tool strategy

MCP can expose useful DELTA capabilities to approved assistants and
internal tools, but it is an interface layer only.

Possible tools: - `compare_api_versions` - `validate_api_spec` -
`find_api_breaking_changes` - `compare_code_snapshots` -
`search_authorized_codebase` - `get_symbol_relationships` -
`analyze_application_impact` - `find_api_consumers` -
`map_changes_to_tests` - `get_application_profile` -
`get_release_readiness` - `get_security_findings` -
`create_reviewed_work_item`

Requirements: - Every tool validates identity, project scope and
permissions in the backend. - Tools return only data the caller is
authorised to see. - Confidential tool results must not be passed to an
LLM. - Do not expose arbitrary shell, SQL, filesystem or network
access. - Mutating tools require explicit confirmation and appropriate
approval. - Log tool invocation metadata without leaking confidential
payloads. - Prefer structured, bounded outputs and pagination.

------------------------------------------------------------------------

## 13. Non-functional requirements

Define measurable targets with platform owners before production
rollout.

### Reliability and performance

-   Asynchronous processing for large jobs.
-   Job recovery, retries and idempotency.
-   Pagination and bounded query sizes.
-   Resource quotas for uploads and analysis.
-   Horizontal scaling for stateless components where needed.
-   Backups, restore tests and disaster recovery.
-   Health checks and service-level monitoring.

### Security and privacy

-   Tenant/project isolation where applicable.
-   Object-level authorization.
-   Secure defaults and least privilege.
-   Egress controls and outbound network tests.
-   Auditability and retention enforcement.
-   Threat modelling and penetration testing.
-   No sensitive payloads in logs or error messages.

### Quality and maintainability

-   Unit, integration, contract and end-to-end tests.
-   Database migration tests.
-   Static analysis and dependency scanning.
-   API schema validation.
-   Reproducible analysis results.
-   Feature flags for controlled rollout.
-   Documentation and operational runbooks.

### Accessibility and usability

-   Keyboard navigation.
-   Accessible labels and contrast.
-   Responsive layouts.
-   Clear error messages and actionable empty states.
-   Evidence and confidence displayed consistently.

------------------------------------------------------------------------

## 14. Delivery roadmap

Use this as a planning sequence, not a promise of fixed dates. Estimate
after repository assessment and enterprise integration discovery.

### Phase 0 --- Repository assessment and security foundation

-   Inspect current DELTA codebase.
-   Document current architecture and preserve existing behavior.
-   Define threat model and data classification integration.
-   Implement identity, project authorization, audit and secure storage
    foundations.
-   Establish egress deny-by-default and confidential/AI separation.
-   Add secure upload validation and sandboxed worker model.

**Exit criteria:** Security boundaries are testable; users and projects
are permission-scoped; uploads are stored safely.

### Phase 1 --- API Intelligence MVP

-   Swagger/OpenAPI upload and immutable versioning.
-   Deterministic API comparison.
-   Breaking-change and compatibility rules.
-   Findings UI, evidence and export.
-   API validation and standards framework.

**Exit criteria:** Reproducible comparisons with test fixtures and
evidence-backed findings.

### Phase 2 --- Code Intelligence MVP

-   Secure ZIP snapshot upload.
-   Java/Spring Boot parsing and symbol index.
-   Git/snapshot comparison.
-   Maven/Gradle dependency analysis.-   Code findings and source navigation.

**Exit criteria:** Users can compare snapshots and inspect structural
changes with source evidence.

### Phase 3 --- Catalog and Impact Intelligence

-   Application/service registry.
-   Ownership metadata.
-   API consumer registry.
-   Code/API relationship mapping.
-   Dependency graph and impact explorer.

**Exit criteria:** DELTA can show confirmed and inferred impact paths
with provenance and coverage.

### Phase 4 --- Quality, security and workflow

-   Test mapping and regression recommendations.
-   CI/test integration adapters.
-   Security finding ingestion.
-   Work item and approval workflows.
-   Release readiness evidence.

**Exit criteria:** A reviewed finding can be tracked through remediation
and verified test/security results.

### Phase 5 --- Product, incident and architecture intelligence

-   Requirement traceability.
-   Incident/deployment correlation.
-   Architecture standards and drift.
-   Technical debt and lifecycle insights.

**Exit criteria:** Cross-functional workflows work using authorised,
current data.

### Phase 6 --- Enterprise portfolio and approved AI

-   Portfolio dashboards.
-   Developer self-service.
-   Advanced analytics.
-   Tachyon integration for approved non-confidential tasks only.
-   Optional MCP interfaces.
-   Additional enterprise connectors.

**Exit criteria:** Independent security validation, operational
readiness, adoption metrics and support processes.

------------------------------------------------------------------------

## 15. Testing and acceptance strategy

Create a test plan for every module. At minimum include:

### Functional tests

-   Valid and invalid Swagger JSON/YAML.
-   Swagger 2.0 and OpenAPI 3.x fixtures.
-   Breaking and non-breaking API changes.
-   Code changes across classes, methods and dependencies.
-   Missing, partial and ambiguous code relationships.
-   Cross-application impact mapping.
-   Job cancellation, retry and duplicate submission.
-   Role-specific UI and authorization.

### Security tests

-   Cross-project and cross-tenant access attempts.
-   Unauthorized repository and report access.
-   Malicious ZIP entries, path traversal and symlinks.
-   Oversized and malformed uploads.
-   OpenAPI external `$ref` SSRF attempts.
-   Secrets embedded in source files.
-   Prompt injection in documents and code comments.
-   Policy engine outage and classification uncertainty.
-   AI gateway bypass attempts.
-   Outbound network monitoring during confidential analysis.
-   Sensitive data leakage in logs, telemetry, exceptions and exports.

### Confidentiality acceptance tests

Use unique synthetic canary strings in confidential test files, API
specs, reports and prompts. During tests: - Run all confidential
workflows. - Capture and inspect outbound network traffic at the
enforcement boundary. - Inspect AI gateway requests, telemetry and error
logs. - Verify that no canary or confidential-derived payload reaches
Tachyon or another LLM. - Verify that if policy, scanner, gateway or
network control fails, the request is blocked. - Have the enterprise
security team independently validate the design.

**Release gate:** No production release of LLM functionality until the
strict no-confidential-data boundary has passed independent
verification.

### Quality acceptance tests

-   Reproducible results for identical source versions and rule
    versions.
-   Every finding has provenance and evidence or is explicitly labelled
    as an inference.
-   Unsupported analysis is reported honestly.
-   No generated test or code patch is labelled verified without actual
    execution and review.
-   Performance and load tests against representative, approved
    datasets.

------------------------------------------------------------------------

## 16. Product metrics

Measure product value with baselines and trends. Do not fabricate
targets.

-   Time to identify API change impact.
-   Percentage of registered consumers identified.
-   Breaking changes detected before release.
-   Percentage of findings with evidence.
-   Codebase indexing coverage and freshness.
-   Change-to-test mapping coverage.
-   Regression defects detected before production.
-   Mean time to investigate incidents.
-   Vulnerability remediation lead time.
-   Requirement-to-test traceability coverage.
-   Release readiness evidence completeness.
-   Application/service ownership coverage.
-   Active adoption by teams and business domains.
-   User feedback and recommendation usefulness.

Avoid using simplistic individual developer activity counts as a proxy
for productivity.

------------------------------------------------------------------------

## 17. Risks and limitations to communicate honestly

-   A Swagger file alone cannot reveal all API consumers.
-   Static analysis cannot fully understand every runtime path,
    reflection pattern or dynamic dependency.
-   Repository snapshots may be stale or incomplete.
-   Ownership data may be missing or outdated.
-   Logs and traces may not be available or may have retention limits.
-   Incident correlation suggests candidates; it does not prove root
    cause.
-   Generated code and tests require human review and actual validation.
-   Enterprise connectors require security approval, credentials, scopes
    and operational support.
-   A knowledge graph is only as accurate as its source data and
    relationship evidence.
-   LLM output can be incorrect; it must not be treated as
    authoritative.
-   Confidentiality cannot rely on prompt wording, redaction or model
    assurances.

Expose coverage, freshness, confidence and source provenance throughout
the product.

------------------------------------------------------------------------

## 18. First implementation task for Copilot

Do not start by implementing every module. Start with repository
discovery and a safe plan.

**Task 1: Assess the existing DELTA repository**

Deliver: 1. Repository tree and technology inventory. 2. Existing
architecture diagram. 3. Current feature inventory mapped to this
README. 4. Database and API inventory. 5. Authentication and
authorization assessment. 6. Data flow and LLM egress assessment. 7.
Security gaps, especially confidential data exposure paths. 8. Proposed
incremental implementation plan with dependencies. 9. Files/modules that
can be reused. 10. Tests and documentation currently available.

Do not modify application code during this assessment unless explicitly
asked.

**Task 2: Implement the first approved increment**

After assessment: 1. Propose the smallest safe implementation slice. 2.
Identify files to change and migration impact. 3. Implement with tests.
4. Run the existing test/build/lint suites. 5. Report actual results and
any failures. 6. Update documentation. 7. Wait for review before moving
to the next major phase.

------------------------------------------------------------------------

## 19. Definition of done for DELTA

DELTA should only be described as enterprise-ready when:

-   Users can access only authorised projects, applications and
    artifacts.
-   API and code analysis is reproducible and evidence-backed.
-   Source versions and analysis provenance are retained appropriately.
-   Impact relationships distinguish confirmed from inferred links.
-   Long-running work is observable, recoverable and
    resource-controlled.
-   Enterprise integrations have scoped credentials, audit and failure
    handling.
-   Confidential data cannot reach an LLM through application, network,
    logging or telemetry paths.
-   Security controls have been independently tested.
-   Human approvals govern consequential external actions.
-   Operational monitoring, backups, recovery and support runbooks
    exist.
-   Adoption and value are measured with real usage data.

------------------------------------------------------------------------

## 20. Final product statement

**DELTA is an enterprise engineering and change intelligence platform
that connects requirements, APIs, code, applications, dependencies,
tests, security findings, incidents and releases. It helps organisations
understand change, discover impact, coordinate remediation and verify
outcomes through evidence-based analysis --- while enforcing strict
confidentiality boundaries and enterprise governance.**

Build DELTA as one coherent platform with shared identity, catalog,
knowledge graph, evidence, workflow and governance foundations. Deliver
it incrementally, preserve the existing codebase, and make every
capability measurable, secure and verifiable.


---

# 21. Release Image Intelligence & Five-Minute Production Incident Triage

This capability belongs **inside DELTA**, not in a separate application. It extends Code Intelligence, Security Intelligence, Test Intelligence, Change & Release Intelligence, the Application/Service Registry, and Incident & Observability Intelligence.

## 21.1 Objective and promise

DELTA should compare a previously deployed release with a candidate release using container image references, immutable image digests and associated build/deployment metadata. It should explain what changed, assess release risk, identify relevant tests and help investigate production failures.

**Five-minute objective:** produce an initial, evidence-backed incident triage within five minutes after receiving sufficient deployment and telemetry context. This is a target for initial triage, not a guarantee of definitive root cause. DELTA must distinguish confirmed facts, strongly supported hypotheses, possible contributors and unknowns. Never label a hypothesis as confirmed root cause without verification.

## 21.2 Release comparison inputs

Accept these from authorised users or CI/CD integrations:

- Previous production image reference/tag and immutable digest.
- Candidate/current release image reference/tag and immutable digest.
- Container registry/repository and application/service.
- Environment, build ID, commit SHA and pipeline run reference.
- Deployment manifest/chart/task-definition version.
- Configuration version or approved configuration diff.
- Deployment timestamp and rollout strategy.
- Associated API contract version and codebase snapshot.
- SBOM and security scan results, if available.

Example:

```text
Application: customer-api
Environment: production

Previous:
  Image: registry.example.internal/customer-api:v1.8.0
  Digest: sha256:<previous-immutable-digest>
  Commit: <previous-commit-sha>

Candidate:
  Image: registry.example.internal/customer-api:v1.9.0
  Digest: sha256:<candidate-immutable-digest>
  Commit: <candidate-commit-sha>
```

These are placeholders, not assumed enterprise endpoints.

**Important:** Tags are mutable. Resolve and retain the immutable digest at analysis/deployment time. Use the digest as the authoritative image identity and retain the tag as a display label. Do not assume a tag alone proves which image was deployed.

Support:
1. **Registry-connected mode:** use an approved read-only registry connector to retrieve metadata and approved image/SBOM information.
2. **Metadata/import mode:** accept image references, digests, build metadata and SBOMs supplied by CI/CD or authorised users when registry access is unavailable.

Do not download, unpack or execute untrusted images in the main application process. Inspect images only in isolated, resource-limited workers with controlled access.

## 21.3 What DELTA compares

### Image and build
- Image digest and manifest metadata.
- Base image and operating system/runtime changes.
- Layer metadata and image size.
- Entrypoint, command, exposed ports and user metadata.
- Build provenance, source commit and build toolchain where recorded.

### Packages, dependencies and vulnerabilities
- Added, removed and upgraded OS/application packages.
- Direct and transitive dependency changes.
- Maven/Gradle dependency changes where evidence is available.
- SBOM differences.
- Vulnerabilities introduced, fixed or unchanged.
- License/policy changes and end-of-life components where approved data is available.

Use approved SBOM formats and security scanners. Preserve scanner source, timestamp and database/rule version. A package version change is not automatically a vulnerability.

### Application and API
- Map image to source commit and codebase snapshot.
- Reuse Code Intelligence for source-level comparison.
- Reuse API Intelligence for contract comparison.
- Show changed classes, methods, endpoints and schemas.
- Identify potentially affected consumers, services and tests.

If source commit, SBOM or API metadata is missing, show a coverage gap. An image alone cannot reveal every source-code or API change.

### Runtime and deployment configuration
Where approved metadata is available, compare:
- Deployment manifests and workload definitions.
- Non-secret configuration metadata and version references.
- Resource requests/limits and health probes.
- Service account/workload identity references.
- Network policy, ingress/egress and rollout strategy.
- Replicas, autoscaling and feature-flag version metadata.

Never retrieve or expose secret values merely to compare deployments.

### Explainable release risk
Assess configurable risk factors such as:
- Breaking API changes.
- High-impact code changes.
- Runtime/base-image upgrades.
- New vulnerabilities or policy violations.
- Configuration/deployment changes.
- Missing or failed tests.
- Application criticality and dependency reach.
- Relevant prior incidents.

Show each factor, rule, evidence, confidence and missing information. A risk score is decision support, not release approval.

## 21.4 Release test intelligence

For each previous-versus-candidate comparison, generate a test and verification plan:

- Unit tests related to changed symbols.
- Integration tests for affected services.
- API compatibility and contract tests.
- Consumer-driven contract tests, if configured.
- Regression tests mapped to changed code/APIs.
- Dependency compatibility checks.
- Security and SBOM scans.
- Container image policy checks.
- Configuration validation.
- Smoke, health and performance checks for designated changes.
- Deployment and rollback readiness checks.

For every check show why it was recommended, the triggering change/risk, whether it is required or advisory, execution system/run ID, status, timestamp and evidence link.

Distinguish `not run`, `queued`, `running`, `passed`, `failed`, `cancelled` and `unknown`. Generated tests are drafts until reviewed and executed. Never claim tests passed without actual results.

## 21.5 Five-minute production incident triage

### Required data

- Authorised incident/alert event and timestamp.
- Affected application, service and environment.
- Deployment/release history and image digests.
- Logs, metrics and distributed traces from approved observability platforms.
- Service dependency map and ownership.
- Recent configuration and feature-flag changes, where available.
- Health checks, test results and relevant change history.

If data sources are disconnected, delayed or incomplete, report reduced coverage. Do not promise a five-minute triage without sufficient context.

### Workflow

1. Receive an authorised alert/incident and establish scope/time window.
2. Identify the deployed image digest, release, commit and configuration version.
3. Retrieve the precomputed previous-versus-current release comparison, or start one.
4. Correlate changes around the incident window: code, APIs, packages, deployment configuration and feature flags.
5. Query authorised logs, metrics and traces for the affected service and dependencies.
6. Rank candidate causes using temporal correlation, error signatures, trace paths, changed components and known patterns.
7. Calculate potential blast radius using the application/service dependency graph.
8. Recommend investigation steps, safe mitigations, rollback considerations and verification checks.
9. Present an initial evidence-backed triage.
10. Capture human-confirmed cause, mitigation, remediation and post-incident tests.

### Suggested five-minute engineering budget

| Stage | Target |
|---|---:|
| Incident ingestion and scope | 30 sec |
| Release/deployment identification | 30 sec |
| Retrieve release diff and service graph | 45 sec |
| Query prioritised telemetry | 90 sec |
| Correlate evidence and rank hypotheses | 60 sec |
| Render triage and notify owners | 45 sec |
| **Total target** | **5 min** |

These are targets to validate under representative load, not guaranteed timings. Precompute release comparisons, keep deployment metadata and service maps fresh, use bounded telemetry queries and run triage asynchronously. Measure p50, p90 and p95.

### Incident output

- Incident ID, service, application and environment.
- Detection/deployment timeline.
- Previous/current image digests.
- Recent code, API, dependency and configuration changes.
- Leading candidate causes, evidence and confidence.
- Logs/traces/metrics links and time ranges.
- Potential blast radius and owners.
- Contradictory evidence and unknowns.
- Recommended investigation and safe mitigation steps.
- Actual test/health-check status.
- Human-confirmed root cause and resolution once established.

Do not automatically roll back, change traffic, disable features, restart production services or modify configuration. Consequential production actions require approved operational workflows and explicit human authorization.

## 21.6 UI workspaces

Add a **Release Intelligence** workspace:
- Select application/service and environment.
- Select previous and candidate releases.
- Enter or resolve image tags and immutable digests.
- View image, package, SBOM, vulnerability, source, API and configuration differences.
- View explainable risk factors.
- View recommended tests separately from actual execution results.
- View approval and deployment status.

Add an **Incident Intelligence** workspace:
- Active incidents and affected services.
- Five-minute triage target and elapsed time.
- Deployment/change timeline.
- Leading hypotheses with evidence.
- Dependency/blast-radius graph.
- Observability links.
- Owner, remediation and post-incident review workflow.

## 21.7 Additional logical data entities

Extend existing tables only if equivalent entities do not already exist:

- `container_registries`
- `container_images`
- `container_image_digests`
- `image_sboms`
- `image_components`
- `image_comparisons`
- `image_comparison_findings`
- `build_records`
- `deployment_records`
- `deployment_config_versions`
- `release_comparisons`
- `release_risk_factors`
- `release_test_plans`
- `release_test_results`
- `observability_connections`
- `incident_events`
- `incident_timelines`
- `incident_evidence`
- `incident_hypotheses`
- `incident_hypothesis_evidence`
- `incident_triage_runs`
- `incident_resolutions`

Store references to external telemetry/artifacts where possible rather than duplicating sensitive log payloads. Apply project authorization, classification, retention and audit to every record.

## 21.8 Integrations

Potential approved integration categories:
- Container registries such as Harbor, Artifactory, ECR, ACR or an internal registry.
- CI/CD build and deployment pipelines.
- SBOM and vulnerability scanners.
- Kubernetes or other deployment platforms, if used.
- Logging, metrics, tracing and alerting platforms.
- Incident management systems.
- Feature-flag/configuration platforms.
- Existing test execution and change-management tools.

These are examples, not assumptions about the organisation's stack. Each connector needs least-privilege credentials, scopes, audit, rate limits, retries, data classification and revocation behavior.

## 21.9 Security controls

- Read-only registry credentials for analysis.
- Immutable digests as release identity.
- No execution of image contents during static inspection.
- Isolated image/SBOM processing workers.
- No registry credentials, secret values or tokens in UI/reports/logs.
- Project and environment authorization for release and incident data.
- Approved telemetry queries and retention.
- No unnecessary copying of production logs into DELTA.
- Confidential release diffs, SBOMs, traces, logs and incident findings stay in the confidential data plane.
- Never send image metadata, code diffs, telemetry, incident evidence or confidential hypotheses to Tachyon or another LLM.
- Use deterministic correlation and local analysis for confidential incident triage.
- Human authorization for production actions.

## 21.10 Acceptance criteria

**Release comparison**
- Previous and candidate image digests are recorded and traceable to deployment/build sources.
- Mutable tag movement is detected or avoided through digest resolution.
- Comparisons are reproducible for the same inputs and scanner/rule versions.
- Missing SBOM/source/configuration metadata is shown as a coverage gap.
- Findings link to evidence and scanner metadata.
- Secret values are never exposed.

**Testing**
- Recommended tests explain which changes triggered them.
- Actual results link to real pipeline/test run IDs.
- Failed, skipped and unexecuted checks are distinguishable.
- No automatic production approval is possible.

**Incident triage**
- Representative incident fixtures produce an initial triage within the agreed five-minute target under defined load and telemetry availability.
- Hypotheses include evidence, timestamps, confidence and missing data.
- Suspected cause is distinguished from confirmed root cause.
- Access is authorised and audited.
- No production mitigation occurs without explicit approved human action.
- Confidential incident evidence never reaches an LLM.

## 21.11 Metrics

- Time from deployment to release comparison availability.
- Percentage of deployments mapped to immutable image digests.
- Percentage of releases with SBOM and source commit provenance.
- Percentage of releases with complete test evidence.
- Breaking changes detected before deployment.
- Release risks discovered before production.
- Incident detection-to-initial-triage time (p50/p90/p95).
- Percentage of incidents with deployment correlation.
- Percentage of hypotheses with linked evidence.
- Time to human-confirmed root cause.
- Time to mitigation and recovery.
- False-positive/low-confidence hypothesis rate.
- Service dependency and telemetry coverage.

Do not optimise only for speed. A fast unsupported explanation is worse than a slightly slower evidence-backed triage.

## 21.12 Roadmap placement

- **Foundation / Phase 2–3:** code-to-build provenance, application/service catalog and dependency relationships.
- **Phase 4:** image digest comparison, SBOM ingestion, test impact and CI/CD integration.
- **Phase 5:** deployment history, observability connectors, incident correlation and rapid triage.
- **Phase 6:** portfolio release/incident analytics and additional approved connectors.

Adjust sequencing after repository assessment and integration discovery. Do not delay the API/code MVP by attempting every production observability integration immediately.

## 21.13 Definition of done

This capability is complete only when DELTA can:
1. Resolve previous and candidate deployed image identities to immutable digests.
2. Compare available image, package, SBOM, source, API and deployment metadata.
3. Show test recommendations separately from actual test outcomes.
4. Correlate production incidents with deployment and observability evidence.
5. Produce initial evidence-backed triage within the agreed five-minute target under tested conditions.
6. Distinguish hypotheses from confirmed root cause.
7. Enforce authorization, audit, retention and the strict no-confidential-data-to-LLM boundary.
8. Require human authorization for production actions.

---

# 22. Current implementation handoff — master instructions for the coding LLM

This section makes the implementation expectations explicit for the current DELTA build. Read Sections 1–21 as the full product specification and this section as the execution contract.

## 22.1 Current project decisions

Treat the following as the current direction unless the existing repository or an explicitly approved enterprise architecture decision proves otherwise:

- DELTA is one standalone enterprise application with a unified UI, backend, identity model, project/application context, evidence model, governance and audit.
- The backend target is Java with Spring Boot. If the repository already uses Spring Boot, preserve and extend it. If it uses another backend, do not replace it automatically: report the difference and propose a migration decision before changing the stack.
- Preserve the existing frontend framework and working user experience. Do not rewrite the frontend merely to match an example architecture.
- Use the existing approved relational database where practical. PostgreSQL is a reference option, not permission to replace an existing enterprise database.
- Deploy DELTA within company-approved infrastructure. Do not assume a particular cloud, Kubernetes platform, registry, source-control product, CI/CD system, observability vendor or internal endpoint.
- Tachyon is an optional enterprise LLM integration for explicitly approved non-confidential use cases only.
- Devin Cloud is not part of the current implementation scope. The current team has web access only and does not have confirmed Devin API access. Do not build a fake Devin connector, scrape or automate the Devin website, or make DELTA depend on Devin. Keep the domain design extensible for future approved agent providers, but do not implement a Devin integration until API access and security approval exist.
- Core DELTA features must work without Tachyon, Devin or any external LLM.
- Confidential and confidential-derived information must never be sent to any LLM, including Tachyon, Devin or another external or internal model. This includes raw data and derived summaries, embeddings, prompts, redacted/tokenized content, findings, metadata, logs, traces and hypotheses.

## 22.2 Product modules to account for

The following is the complete capability inventory. It is a product target, not an instruction to implement every module in one release.

1. API Intelligence Hub.
2. Code Intelligence Hub.
3. Enterprise Application & Service Registry.
4. Enterprise Knowledge Graph & Impact Intelligence.
5. API Consumer Studio.
6. API Producer Studio.
7. Test & Quality Intelligence.
8. Security & Risk Intelligence.
9. Incident & Observability Intelligence.
10. Product & Requirements Intelligence.
11. Architecture & Technical Debt Intelligence.
12. Change & Release Intelligence.
13. Developer Self-Service & Knowledge Portal.
14. Enterprise Portfolio Intelligence.
15. Workflow & Automation Intelligence.
16. Documentation & Communication Intelligence.
17. Enterprise foundations: identity, authorization, data governance, provenance, integrations, audit, reliability, monitoring, backup and recovery.
18. Release Image Intelligence.
19. Five-minute initial Production Incident Triage.

Modules 18 and 19 are integrated DELTA capabilities, not separate applications. They reuse the catalog, code intelligence, dependency graph, security, testing, release and observability foundations.

## 22.3 Implementation priority

Use this order as a default. Re-sequence only after repository inspection, dependency analysis and a written explanation.

### Stage 0 — Repository discovery and architecture baseline

- Inspect the full repository, build files, frontend, backend, database schema and migrations, configuration, authentication, tests, deployment files and existing integrations.
- Produce a feature inventory mapped to this specification.
- Identify reusable code, duplicate functionality, unfinished work, architectural risks and security gaps.
- Map every existing route, controller, service, repository, entity and UI screen relevant to the product.
- Identify whether Spring Boot is already present and document its version and conventions.
- Do not change application code during this assessment.
- Deliver an implementation plan with dependencies, risks, file-level impact and proposed milestones.

### Stage 1 — Enterprise security and shared foundations

- Establish authentication integration, role-based and object-level authorization, project/application/environment scope and least privilege.
- Establish the data classification and policy decision service.
- Enforce the confidential data plane and approved AI plane separation.
- Establish deny-by-default egress controls and independently test outbound traffic.
- Establish secure upload, encrypted storage, malware scanning, file validation, size limits and isolated processing workers.
- Establish audit, provenance, retention and deletion controls.
- Add asynchronous job infrastructure using existing approved capabilities.
- Establish common evidence, finding, source-version and analysis-run models.

Do not add LLM functionality until the confidentiality boundary has been independently tested.

### Stage 2 — API Intelligence MVP

- Implement secure Swagger/OpenAPI JSON and YAML upload.
- Support Swagger 2.0 and OpenAPI 3.x with explicit parser/version handling.
- Store immutable source versions, checksums and provenance.
- Implement deterministic version comparison and breaking-change classification.
- Add standards validation, findings, evidence drill-down, comparison history and export controls.
- Build the API Intelligence UI and tests.

### Stage 3 — Java/Spring Boot Code Intelligence MVP

- Implement secure source snapshot upload initially if repository integration is not approved or available.
- Add a provider abstraction for future approved source-control integrations.
- Parse Java source and Spring Boot structures using appropriate parsers and symbol resolution.
- Analyse controllers, routes, services, repositories, DTOs, configuration, exception handling, dependencies and call relationships where statically provable.
- Compare snapshots/commits and show file, line, class, method and dependency changes.
- Add Maven/Gradle dependency analysis.
- Mark uncertain or inferred relationships explicitly.
- Build isolated, resource-limited analysis workers and progress tracking.

### Stage 4 — Impact, test and producer/consumer intelligence

- Link API operations to consumer applications and source evidence.
- Link code changes to impacted APIs, services, tests and owners where evidence exists.
- Add requirement-to-API/code/test traceability.
- Recommend regression tests with reasons and triggering changes.
- Integrate approved test execution systems when credentials and interfaces are available.
- Distinguish recommended tests from actual test runs and results.
- Add API producer readiness and consumer migration workspaces.

### Stage 5 — Release Image Intelligence

- Accept previous and candidate image references, tags and immutable digests.
- Resolve tags to digests wherever registry access is approved; never treat a mutable tag as authoritative image identity.
- Support approved read-only registry integration and metadata/SBOM import modes.
- Compare image manifests, base image, OS/runtime, layers, package inventories, SBOMs, vulnerability findings, build provenance, source commits and deployment metadata.
- Compare approved non-secret deployment configuration metadata. Never expose secret values.
- Correlate image contents with code snapshots, API contracts, dependency findings and test evidence when traceable.
- Recommend tests and show actual test outcomes separately.
- Use isolated workers for image/SBOM inspection. Do not execute untrusted image contents in the main application.
- Show missing SBOM, source provenance, registry or configuration information as explicit coverage gaps.

### Stage 6 — Incident Intelligence and five-minute initial triage

- Integrate approved incident, alert, deployment, log, metric, trace, service catalog and ownership sources.
- Correlate incidents with deployed image digests, release records, commits, configuration changes, feature flags and dependency changes.
- Use deterministic local correlation and evidence ranking for confidential production data.
- Produce initial evidence-backed triage within a five-minute target under defined and tested data-availability and load conditions.
- Show confirmed facts, candidate hypotheses, evidence, timestamps, confidence, contradictory evidence, missing information and possible blast radius.
- Never label a candidate hypothesis as confirmed root cause without human verification.
- Do not automatically roll back, restart services, change traffic, disable features or modify production configuration.
- Measure p50, p90 and p95 triage times and time to human-confirmed root cause.

### Stage 7 — Enterprise catalog, security, architecture and portfolio expansion

- Expand the application/service catalog, ownership, dependencies and lifecycle metadata.
- Add approved SAST/SCA/secrets/container scanner integrations.
- Add architecture rule checks, technical debt, requirement traceability and portfolio analytics.
- Add workflow, notifications, approvals and work-management integrations.
- Add developer self-service and documentation capabilities.
- Add MCP interfaces only where there is a concrete use case. MCP must call the same authorized backend services; it must not bypass policy or become the business logic layer.

## 22.4 Spring Boot engineering expectations

Use the existing project conventions. Where no conventions exist, use clear domain boundaries and standard Spring Boot patterns.

- Keep controllers thin. Put business logic in services/domain components.
- Use DTOs for API boundaries; do not expose persistence entities directly.
- Validate all request fields and uploaded content.
- Use explicit authorization checks at service/resource level, not only UI visibility.
- Use database migrations compatible with the existing migration tool.
- Use transactions deliberately and avoid holding transactions open during long-running analysis.
- Use asynchronous jobs for parsing, comparisons, scans and incident triage.
- Make jobs idempotent, retryable, cancellable where safe and observable.
- Use typed error responses without internal stack traces or sensitive payloads.
- Add pagination, filtering and bounded result sizes.
- Use an outbound HTTP client with connection/read timeouts, bounded retries, circuit breaking where justified and destination allowlisting.
- Keep secrets in the approved secret manager or injected runtime secret mechanism.
- Add unit, integration, repository, API contract and security tests.
- Do not introduce new infrastructure or dependencies without documenting why they are necessary.

## 22.5 Core domain contracts

Reuse existing entities where equivalent. Do not create duplicate tables simply because a name appears below.

The logical model should cover:

- Identity, roles, permissions, project membership and team membership.
- Projects, business domains, applications, services, environments, owners and support groups.
- API definitions, immutable API versions, operations, schemas, comparisons, findings and standards.
- Codebases, source providers, immutable snapshots, repositories, commits, files, symbols, relationships, analysis jobs and findings.
- Requirements, artifacts, evidence, traceability relationships, API consumers and application dependencies.
- Test suites, test cases, test runs, test results, coverage and quality findings.
- Security findings, scanner evidence, affected components and remediation records.
- Container registries, image references, immutable digests, manifests, SBOMs, components, image comparisons and image findings.
- Builds, deployment records, release comparisons, deployment configuration versions and release risk factors.
- Incidents, incident timelines, telemetry evidence references, hypotheses, hypothesis evidence, triage runs and confirmed resolutions.
- Work items, approvals, decisions, integrations, sync jobs, audit events, classifications, policy decisions and retention policies.

Important records should carry appropriate project/application/environment scope, timestamps, status, source provenance, version identifiers and audit metadata. Use foreign keys and indexes. Keep sensitive payloads out of logs and generic analytics tables.

## 22.6 Evidence and confidence contract

Every material finding or relationship should expose, where applicable:

- Finding or relationship identifier.
- Finding category and severity.
- Confirmed, inferred, suspected or unknown state.
- Explanation of the rule or analysis method.
- Source artifact and immutable version/digest.
- File, line, symbol, API path, package, deployment or telemetry reference.
- Timestamp and analysis engine/rule version.
- Confidence or evidence strength, with documented meaning.
- Missing inputs and analysis limitations.
- Links to actual test/scanner/CI run IDs where relevant.

Do not fabricate owners, consumers, dependencies, test execution, scan results, telemetry observations or deployment state. Show unknown or unavailable values honestly.

## 22.7 UI implementation expectations

Maintain one coherent DELTA application shell. Provide role-aware navigation and workspaces for:

- Home / My Work.
- Projects.
- API Intelligence.
- API Producer and Consumer Studios.
- Code Intelligence.
- Impact Explorer.
- Application & Service Catalog.
- Testing & Quality.
- Security & Risk.
- Requirements & Traceability.
- Release Intelligence.
- Incident Intelligence.
- Architecture & Technical Debt.
- Developer Self-Service.
- Workflows & Approvals.
- Enterprise Portfolio Analytics.
- Administration and integrations.

Use consistent filters, project/application/environment scope, version selectors, status indicators, evidence panels, comparison views, dependency graphs, job progress and clear empty/loading/error states. Do not create navigation screens for features that have no backend implementation; mark planned or disconnected features accurately.

## 22.8 Integrations: implement adapters, not assumptions

Potential integration categories include source control, registries, CI/CD, test execution, ALM/work management, security scanners, observability, incident management, identity and documentation.

For each integration:

1. Confirm the system exists and is approved.
2. Confirm the supported API/protocol and version.
3. Define the minimum required scopes.
4. Define read/write permissions separately.
5. Define project/environment mapping.
6. Define classification and retention.
7. Define rate limits, retries, timeouts and failure behavior.
8. Define audit events and credential revocation.
9. Add mock/test implementations for local development.
10. Show “not configured” or “not connected” until a real connection is verified.

Do not invent URLs, tokens, organization IDs, repository names, credentials, internal endpoints or integration availability.

## 22.9 LLM and external-agent rules

- No confidential or confidential-derived data may reach any LLM.
- Do not use LLMs for deterministic API diffs, code parsing, SBOM comparison, vulnerability scanning, release risk calculation or confidential incident triage.
- Tachyon may be used only for approved non-confidential content, through a controlled gateway.
- Do not allow a user to override classification or policy decisions.
- If classification or inspection fails, block the request.
- Do not send confidential data after redaction, masking, summarization, tokenization, embedding or pseudonymization.
- Devin is not currently available as an API integration. Do not automate its web UI or claim it is connected.
- Do not add any other external agent provider without explicit approval and a verified supported integration.
- The application must remain fully useful when all LLM/agent providers are disabled or unavailable.

## 22.10 Required developer workflow for every increment

For each implementation increment:

1. State the feature and user problem being solved.
2. Identify existing code to reuse.
3. List the exact files/components expected to change.
4. Describe database migration impact.
5. Describe API contract changes.
6. Describe authorization and data-classification impact.
7. Implement the smallest complete vertical slice.
8. Add tests before declaring completion.
9. Run the relevant build, unit, integration, contract, lint and security checks available in the repository.
10. Report actual commands and results. Never claim a test ran if it did not.
11. Update technical documentation and configuration examples.
12. Summarize changed files, migration instructions, feature flags, operational considerations and known gaps.
13. Stop for human review before starting the next major increment.

If a dependency or enterprise integration is unavailable, implement a clean interface and a mock/local test adapter. Do not simulate a successful production connection.

## 22.11 Required initial response from the coding LLM

Before editing any code, the coding LLM must return:

1. Repository technology inventory and current architecture.
2. Existing feature-to-specification mapping.
3. Current frontend/backend/database/API inventory.
4. Current security and confidentiality data-flow assessment.
5. Existing code and components that can be reused.
6. Missing features grouped by priority.
7. Dependency map and proposed delivery sequence.
8. Proposed first vertical slice, including files, migrations, endpoints and tests.
9. Risks, assumptions and decisions requiring human input.

It must then wait for explicit approval to implement the first vertical slice.

## 22.12 Global definition of done

A feature is not complete because a screen, button, mock response or generated explanation exists. It is complete only when:

- The end-to-end user workflow works.
- Backend authorization is enforced.
- Data classification and confidentiality rules are enforced.
- Data is persisted and versioned appropriately.
- Findings have traceable evidence.
- Errors, retries and job status are handled.
- Tests cover normal, boundary, failure and authorization cases.
- No external integration is falsely represented as connected.
- Documentation and operational notes are updated.
- Actual test results are reported.

The platform is enterprise-ready only after the broader controls in Section 19 are demonstrated and independently validated.