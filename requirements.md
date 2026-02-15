# Requirements Document

## Introduction

The IDE-less Repository Intelligence & Repair System is a Gemini-powered platform that transforms messy, AI-generated, or rapidly prototyped GitHub repositories into clear, structured, and safer software systems. The system provides visual repository exploration through interactive structural graphs and autonomous repair capabilities without requiring traditional IDE environments.

## Glossary

- **System**: The IDE-less Repository Intelligence & Repair System
- **Repository**: A GitHub repository containing source code to be analyzed
- **Structural_Graph**: Interactive React Flow visualization of repository structure (project → modules → files → dependencies → risk points)
- **Backend_Pipeline**: NestJS-based autonomous service that performs repository analysis and repair operations through staged processing
- **Repair_Plan**: Deterministic sequence of actions to improve repository structure, security, and scalability
- **Sandboxed_Environment**: Isolated folder-based execution environment for safe repository analysis and modification
- **Graph_Node**: Individual element in the structural graph representing a component of the repository (ProjectNode, ModuleNode, FileNode, RiskNode)
- **Risk_Point**: Identified security, scalability, or structural vulnerability in the codebase attached to graph nodes
- **Semantic_Diff**: Comparison showing meaningful changes between repository states including graph deltas and risk surface changes
- **Workspace**: Main application interface where all repository interaction occurs through state transitions
- **Node_Action**: User-initiated operation on graph nodes (refactor, harden, add tests)
- **Run**: Execution instance of an approved repair plan in sandboxed environment

## Requirements

### Requirement 1: Repository URL Input and Submission

**User Story:** As a developer, I want to paste a Git repository URL and submit it for analysis, so that I can quickly start analyzing any public repository without authentication.

#### Acceptance Criteria

1. WHEN a user visits the landing page, THE System SHALL provide a clear value proposition and repository URL input form
2. THE System SHALL accept Git repository URLs in standard formats (https://github.com/user/repo, git@github.com:user/repo.git)
3. THE System SHALL validate the URL format before submission
4. WHEN a user submits a valid repository URL, THE System SHALL begin the ingestion process
5. WHEN a user submits an invalid URL, THE System SHALL display clear validation error messages

### Requirement 2: Repository Ingestion and Canonicalization

**User Story:** As a developer, I want the system to ingest the repository from the provided URL and understand its structure, so that it can provide meaningful analysis and improvements.

#### Acceptance Criteria

1. WHEN a repository URL is submitted, THE System SHALL clone the repository into a sandboxed environment
2. THE System SHALL detect branch, commit, monorepo structure, runtime, package manager, and test framework
3. THE System SHALL parse the basic file tree structure and configuration files
4. WHEN ingestion completes, THE System SHALL create a RepoSnapshot with metadata
5. WHEN ingestion fails (invalid URL, network issues, access denied), THE System SHALL provide clear error messages and retry options

### Requirement 3: Interactive Graph Visualization in Workspace

**User Story:** As a user, I want to explore the repository through an interactive React Flow graph in a dedicated workspace, so that I can understand the codebase structure visually.

#### Acceptance Criteria

1. WHEN repository analysis is complete, THE System SHALL navigate to the workspace page with the structural graph
2. THE Structural_Graph SHALL use React Flow to render nodes (ProjectNode, ModuleNode, FileNode, RiskNode) and edges (CONTAINS, IMPORTS, HAS_RISK)
3. WHEN a user clicks on any graph node, THE System SHALL open a side panel with node details and available actions
4. WHEN a user hovers over any node, THE System SHALL display metadata including path, size, and risk count
5. THE System SHALL support graph navigation including zoom and pan capabilities
6. THE System SHALL maintain workspace state transitions: GRAPH → PLAN → RUNNING → RESULTS

### Requirement 4: Node Actions and Intent Processing

**User Story:** As a user, I want to request specific actions on graph nodes through the side panel, so that I can initiate targeted improvements with clear intent.

#### Acceptance Criteria

1. WHEN a user clicks on a graph node, THE System SHALL display a NodePanel with node context and available actions
2. THE System SHALL provide action buttons for "Refactor", "Harden", and "Add Tests" based on node type
3. THE System SHALL allow users to provide optional text input describing their intent
4. WHEN a user clicks "Generate Plan", THE System SHALL create a repair plan based on the selected node and user intent
5. THE System SHALL queue the plan generation request for backend pipeline processing

### Requirement 5: Backend Pipeline Processing

**User Story:** As a system operator, I want the NestJS backend to process improvement requests through a reliable staged pipeline, so that complex repository modifications are handled safely and systematically.

#### Acceptance Criteria

1. THE Backend_Pipeline SHALL use NestJS with Postgres, Prisma, Redis, and BullMQ for reliable async job processing
2. WHEN a plan generation request is received, THE Backend_Pipeline SHALL analyze the request scope and dependencies
3. THE Backend_Pipeline SHALL generate deterministic repair plans with ordered steps, target nodes, and rationale
4. THE Backend_Pipeline SHALL maintain traceId logging for all requests and runs
5. THE Backend_Pipeline SHALL support concurrent processing of multiple repository URLs through job queues

### Requirement 6: Plan Review and Approval Workflow

**User Story:** As a user, I want to review generated repair plans in a clear interface before execution, so that I maintain control over changes to my repository.

#### Acceptance Criteria

1. WHEN a repair plan is generated, THE System SHALL display the PlanViewer component with plan details
2. THE System SHALL show ordered plan steps, affected files list, and rationale per step
3. THE System SHALL provide "Approve & Run" and "Reject" buttons for user decision
4. WHEN a user approves a plan, THE System SHALL transition to the RUNNING state and execute the plan
5. WHEN a user rejects a plan, THE System SHALL return to the GRAPH state and discard the plan

### Requirement 7: Sandboxed Execution and Verification

**User Story:** As a user, I want all repository modifications to be executed safely in isolated sandbox folders with comprehensive verification, so that I can trust the system won't break my code.

#### Acceptance Criteria

1. WHEN executing repair plans, THE System SHALL create isolated sandbox folders for all modifications
2. THE System SHALL apply code edits according to the plan and run dependency install, build, and tests
3. THE System SHALL display RunStatus component showing execution progress, status indicators, and collapsible logs
4. WHEN builds or tests fail, THE System SHALL provide failure details and maintain rollback capability
5. THE System SHALL generate patch.diff files for all successful modifications

### Requirement 8: Results Analysis and Semantic Diff Generation

**User Story:** As a user, I want to see comprehensive before-and-after analysis including code diffs and risk changes, so that I can understand exactly what improved and what remains.

#### Acceptance Criteria

1. WHEN modifications are complete, THE System SHALL transition to RESULTS state and display DiffResults component
2. THE System SHALL provide read-only code diff showing specific file modifications
3. THE System SHALL generate risk delta summary showing security and structural improvements
4. THE System SHALL include explanation sections covering what changed, why it changed, and what remains unsafe
5. THE System SHALL rebuild the graph from modified repository and compute residual risk with confidence scores

### Requirement 9: Pull Request Creation and Export

**User Story:** As a user, I want to create pull requests or export patches from successful modifications, so that I can integrate improvements back into the repository with full control.

#### Acceptance Criteria

1. WHEN results analysis is complete, THE System SHALL display PublishActions component with "Create Pull Request" or "Export Patch" options
2. THE System SHALL show confirmation dialog before creating pull requests
3. WHEN pull request creation is requested, THE System SHALL provide instructions or integration options for the target repository
4. THE System SHALL support exporting artifacts including patches, architecture maps, risk registers, and compliance reports
5. THE System SHALL maintain audit trails of all modifications and approvals for governance

### Requirement 10: One-Click Node Operations

**User Story:** As a user, I want to perform common repository improvements through simple node interactions, so that I can quickly address issues without complex workflows.

#### Acceptance Criteria

1. THE System SHALL provide endpoints for POST /node-actions/refactor, /harden, and /add-tests
2. WHEN a user triggers a node action, THE System SHALL execute the full pipeline: CREATE_PLAN → APPLY_PLAN → VERIFY_RUN → DIFF_RUN
3. THE System SHALL show progress through workspace state transitions for each node action
4. THE System SHALL display before-and-after graph changes for completed node operations
5. THE System SHALL maintain the same safety and verification standards for one-click operations as manual plan approval

### Requirement 11: Demo Mode and Full Pipeline Orchestration

**User Story:** As a stakeholder, I want to see complete end-to-end demonstrations of repository transformation, so that I can understand the full value proposition and capabilities.

#### Acceptance Criteria

1. THE System SHALL provide a POST /demo/repair endpoint that orchestrates the full pipeline end-to-end
2. THE System SHALL support demo scenarios: messy repo → structural map → risk identification → automated fixes → verification → before/after comparison
3. THE System SHALL provide GET /runs/:runId/timeline endpoint for playback of transformation steps
4. THE System SHALL generate visually compelling before-and-after comparisons for demonstration purposes
5. THE System SHALL maintain demo-ready artifacts including snapshots, diffs, and explanatory reports