# Design Document: Repository Intelligence System

## Overview

The IDE-less Repository Intelligence & Repair System is a web-based platform built with Next.js frontend and NestJS backend that transforms complex, messy repositories into understandable and maintainable codebases through visual analysis and autonomous repair capabilities. The system follows a graph-first, state-driven approach with explicit user control at every step.

The system consists of three main layers:

1. **Frontend Interface**: Next.js + React Flow application providing interactive graph visualization and workspace-based user interaction
2. **Backend Pipeline**: NestJS-based microservices architecture with staged processing using Postgres, Redis, and BullMQ for reliable async operations
3. **Sandboxed Execution**: Isolated folder-based environment for safe repository modification and verification

The user journey follows: **Paste URL → Understand → Decide → Execute → Verify → Publish** through workspace state transitions: **GRAPH → PLAN → RUNNING → RESULTS**.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer (Next.js)"
        LANDING[Landing Page]
        LOGIN[GitHub OAuth]
        INJECT[Repository Selection]
        WORKSPACE[Workspace /project/[id]]
    end
    
    subgraph "Workspace Components"
        GRAPH[SystemGraph - React Flow]
        PANEL[NodePanel - Actions]
        PLAN[PlanViewer - Review]
        RUN[RunStatus - Progress]
        DIFF[DiffResults - Analysis]
        PUBLISH[PublishActions - PR Creation]
    end
    
    subgraph "NestJS Backend Services"
        PROJECTS[Projects Module]
        INGEST[Ingestion Module]
        GRAPH_SVC[Graph Module]
        ANALYSIS[Analysis Module]
        PLANNING[Planning Module]
        RUNS[Runs Module]
        DIFF_SVC[Diff Module]
        ACTIONS[NodeActions Module]
    end
    
    subgraph "Infrastructure"
        POSTGRES[(Postgres + Prisma)]
        REDIS[(Redis + BullMQ)]
        SANDBOX[Sandbox Service]
        STORAGE[Storage Service]
        GEMINI[Gemini API]
    end
    
    WORKSPACE --> GRAPH
    WORKSPACE --> PANEL
    WORKSPACE --> PLAN
    WORKSPACE --> RUN
    WORKSPACE --> DIFF
    WORKSPACE --> PUBLISH
    
    GRAPH --> PROJECTS
    PANEL --> ACTIONS
    PLAN --> PLANNING
    RUN --> RUNS
    DIFF --> DIFF_SVC
    PUBLISH --> PROJECTS
    
    PROJECTS --> POSTGRES
    INGEST --> SANDBOX
    ANALYSIS --> GEMINI
    PLANNING --> GEMINI
    RUNS --> SANDBOX
    
    INGEST --> REDIS
    ANALYSIS --> REDIS
    PLANNING --> REDIS
    RUNS --> REDIS
```

### Service Architecture

The system employs a NestJS microservices architecture with staged pipeline processing:

**Frontend Services (Next.js)**:
- **Landing Page**: Value proposition and repository URL input form
- **Workspace**: Single-page application managing all repository interaction through state transitions

**Backend Modules (NestJS)**:
- **Projects Module**: Repository metadata and project lifecycle management
- **Ingestion Module**: Repository cloning, parsing, and canonicalization
- **Graph Module**: React Flow graph generation and structural analysis
- **Analysis Module**: AI-powered risk detection and architectural analysis
- **Planning Module**: Repair plan generation based on user intent and node selection
- **Runs Module**: Sandboxed execution orchestration and verification
- **Diff Module**: Semantic diff generation and before/after comparison
- **NodeActions Module**: One-click operations (refactor, harden, add-tests)

**Infrastructure Services**:
- **Postgres + Prisma**: Transactional data, metadata, and audit logs
- **Redis + BullMQ**: Async job queues and worker management
- **Sandbox Service**: Isolated folder-based execution environments
- **Storage Service**: Artifact storage for patches, reports, and snapshots
- **Gemini Integration**: AI-powered analysis and plan generation

## Components and Interfaces

### Frontend Components

### Frontend Components

#### Workspace State Management
- **Technology**: Next.js with React Context/State
- **Responsibilities**: 
  - Manage workspace state transitions: GRAPH → PLAN → RUNNING → RESULTS
  - Handle user authentication and session management
  - Coordinate component communication and data flow
- **Interface**: Single-page application at `/project/[id]` with state-driven UI updates

#### SystemGraph Component (React Flow)
- **Technology**: React Flow with custom node types
- **Responsibilities**: 
  - Render interactive repository structure with ProjectNode, ModuleNode, FileNode, RiskNode
  - Handle graph interactions (click, hover, zoom, pan)
  - Display edges for CONTAINS, IMPORTS, HAS_RISK relationships
  - Support visual navigation and exploration
- **Interface**: Consumes graph data from Graph API, sends node selection events to NodePanel

#### NodePanel Component
- **Technology**: React with TypeScript
- **Responsibilities**:
  - Display selected node context (name, type, metadata)
  - Provide action buttons (Refactor, Harden, Add Tests) based on node type
  - Accept optional user intent text input
  - Trigger plan generation via "Generate Plan" button
- **Interface**: Receives node selection from SystemGraph, sends plan requests to Planning API

#### PlanViewer Component
- **Technology**: React modal/inline component
- **Responsibilities**:
  - Display generated repair plans with ordered steps and rationale
  - Show affected files list and expected outcomes
  - Provide "Approve & Run" and "Reject" decision buttons
  - Handle plan approval workflow
- **Interface**: Receives plan data from Planning API, sends approval to Runs API

#### RunStatus Component
- **Technology**: React with real-time updates
- **Responsibilities**:
  - Display execution progress with status indicators
  - Show collapsible logs and detailed progress steps
  - Handle build/test result summaries
  - Provide transparent execution monitoring
- **Interface**: Receives execution updates from Runs API via WebSocket/polling

#### DiffResults Component
- **Technology**: React with code diff visualization
- **Responsibilities**:
  - Display read-only code diffs with syntax highlighting
  - Show risk delta summaries and improvement metrics
  - Present explanatory sections (what/why/remains)
  - Provide comprehensive before-and-after analysis
- **Interface**: Receives diff data from Diff API, displays results for user review

#### PublishActions Component
- **Technology**: React with GitHub integration
- **Responsibilities**:
  - Provide "Create Pull Request" functionality
  - Show confirmation dialogs for destructive actions
  - Display success states with PR links
  - Handle artifact export options
- **Interface**: Sends PR creation requests to Projects API, handles GitHub integration

### Backend Components

### Backend Components

#### Projects Module
```typescript
interface ProjectsService {
  createProject(repoUrl: string): Promise<Project>
  ingestRepository(projectId: string): Promise<RepoSnapshot>
  getProjectGraph(projectId: string, ref?: string): Promise<StructuralGraph>
  createPullRequest(projectId: string, runId: string): Promise<PullRequestResult>
}

interface Project {
  id: string
  repoUrl: string
  repoMetadata: RepoMetadata
  currentSnapshot: string
  status: 'ingesting' | 'ready' | 'analyzing' | 'error'
  createdAt: Date
}

interface RepoMetadata {
  name: string
  primaryLanguage: string
  size: number
  branch: string
  commit: string
  packageManager: string
  testFramework?: string
  isMonorepo: boolean
}
```

#### Ingestion Module
```typescript
interface IngestionService {
  cloneRepository(repoUrl: string): Promise<SandboxPath>
  parseRepositoryStructure(sandboxPath: string): Promise<FileTree>
  detectTechnologies(sandboxPath: string): Promise<TechStack>
  createSnapshot(projectId: string, sandboxPath: string): Promise<RepoSnapshot>
}

interface RepoSnapshot {
  id: string
  projectId: string
  version: number
  sandboxPath: string
  fileTree: FileTree
  techStack: TechStack
  timestamp: Date
}

interface TechStack {
  languages: string[]
  frameworks: string[]
  packageManager: string
  buildTool?: string
  testFramework?: string
  runtime: string
}
```

#### Analysis Module
```typescript
interface AnalysisService {
  analyzeArchitecture(snapshotId: string): Promise<ArchitectureAnalysis>
  identifyRisks(snapshotId: string): Promise<RiskAssessment>
  generateStructuralGraph(analysisId: string): Promise<StructuralGraph>
}

interface ArchitectureAnalysis {
  id: string
  snapshotId: string
  modules: ModuleInfo[]
  dependencies: DependencyRelation[]
  smells: ArchitectureSmell[]
  metrics: ArchitectureMetrics
}

interface RiskAssessment {
  id: string
  analysisId: string
  securityRisks: SecurityRisk[]
  scalabilityRisks: ScalabilityRisk[]
  maintainabilityRisks: MaintainabilityRisk[]
  overallScore: number
}

interface SecurityRisk {
  type: 'missing_validation' | 'broken_auth' | 'injection_surface' | 'unsafe_exec' | 'secret_exposure'
  severity: 'low' | 'medium' | 'high' | 'critical'
  location: CodeLocation
  description: string
  remediation: string[]
  affectedNodes: string[]
}
```

#### Planning Module
```typescript
interface PlanningService {
  generatePlan(request: PlanRequest): Promise<RepairPlan>
  validatePlan(planId: string): Promise<ValidationResult>
  approvePlan(planId: string, userId: string): Promise<ApprovalResult>
}

interface PlanRequest {
  projectId: string
  snapshotId: string
  selectedNodeIds: string[]
  userIntent?: string
  actionType: 'refactor' | 'harden' | 'add_tests' | 'custom'
}

interface RepairPlan {
  id: string
  projectId: string
  snapshotId: string
  steps: PlanStep[]
  affectedFiles: string[]
  rationale: string
  estimatedDuration: number
  riskLevel: 'low' | 'medium' | 'high'
  status: 'pending' | 'approved' | 'rejected' | 'executed'
}

interface PlanStep {
  order: number
  type: 'refactor' | 'security_harden' | 'add_tests' | 'cleanup'
  description: string
  targetNodes: string[]
  expectedChanges: string[]
}
```

#### Runs Module
```typescript
interface RunsService {
  executeRun(projectId: string, planId: string): Promise<RunExecution>
  monitorRun(runId: string): Promise<RunStatus>
  getRun(runId: string): Promise<RunResult>
}

interface RunExecution {
  id: string
  projectId: string
  planId: string
  sandboxPath: string
  status: 'queued' | 'running' | 'success' | 'failed'
  startedAt: Date
  progress: RunProgress[]
}

interface RunResult {
  id: string
  success: boolean
  appliedChanges: AppliedChange[]
  buildResult: BuildResult
  testResults: TestResult[]
  patchFile: string
  duration: number
  errors: RunError[]
}

interface BuildResult {
  success: boolean
  output: string
  errors: string[]
  warnings: string[]
  duration: number
}
```

### Data Models

#### Structural Graph Model (React Flow Compatible)
```typescript
interface StructuralGraph {
  nodes: ReactFlowNode[]
  edges: ReactFlowEdge[]
  metadata: GraphMetadata
  layout: LayoutConfig
}

interface ReactFlowNode {
  id: string
  type: 'project' | 'module' | 'file' | 'risk'
  data: NodeData
  position: { x: number; y: number }
  style?: CSSProperties
}

interface NodeData {
  label: string
  metadata: NodeMetadata
  actions: NodeAction[]
  riskCount?: number
  size?: number
  path?: string
}

interface ReactFlowEdge {
  id: string
  source: string
  target: string
  type: 'contains' | 'imports' | 'has_risk'
  animated?: boolean
  style?: CSSProperties
}

interface NodeAction {
  type: 'refactor' | 'harden' | 'add_tests'
  label: string
  available: boolean
  description: string
}
```

#### Workspace State Model
```typescript
interface WorkspaceState {
  currentState: 'GRAPH' | 'PLAN' | 'RUNNING' | 'RESULTS'
  project: Project
  graph: StructuralGraph
  selectedNodes: string[]
  activePlan?: RepairPlan
  activeRun?: RunExecution
  results?: RunResult
  diff?: SemanticDiff
}

interface StateTransition {
  from: WorkspaceState['currentState']
  to: WorkspaceState['currentState']
  trigger: 'user_action' | 'plan_generated' | 'plan_approved' | 'run_completed'
  data?: any
}
```

#### Pipeline Job Model
```typescript
interface PipelineJob {
  id: string
  type: 'INGEST_REPO' | 'BUILD_GRAPH' | 'ANALYZE_REPO' | 'CREATE_PLAN' | 'APPLY_PLAN' | 'VERIFY_RUN' | 'DIFF_RUN'
  projectId: string
  status: 'queued' | 'active' | 'completed' | 'failed'
  progress: number
  data: JobData
  traceId: string
  createdAt: Date
  startedAt?: Date
  completedAt?: Date
}

interface JobData {
  input: Record<string, any>
  output?: Record<string, any>
  error?: string
  logs: string[]
}
```

## Data Models

### Core Domain Models

The system operates on several key data models that represent different aspects of repository intelligence:

#### Repository Model
Represents the complete state and metadata of a repository being analyzed.

#### Analysis Model  
Contains the results of AI-powered code analysis, including architectural insights, dependency mappings, and identified improvement opportunities.

#### Risk Assessment Model
Categorizes and prioritizes security, scalability, and maintainability issues found in the codebase.

#### Repair Plan Model
Defines a sequence of deterministic actions to address identified issues, including validation steps and rollback procedures.

#### Execution Context Model
Tracks the state of repair plan execution, including progress, results, and any encountered issues.

### Data Flow

The system follows a simplified 10-stage pipeline architecture:

1. **URL Submission Flow**: Repository URL Input → Validation → Project Creation
2. **Ingestion Flow**: Repository URL → Clone to Sandbox → Parse Structure → Create Snapshot
3. **Graph Generation Flow**: Snapshot → Architecture Analysis → Risk Assessment → React Flow Graph
4. **Interaction Flow**: Node Selection → Action Request → Intent Capture → Plan Generation
5. **Approval Flow**: Plan Review → User Decision → Approval/Rejection → State Transition
6. **Execution Flow**: Approved Plan → Sandbox Execution → Build/Test → Verification
7. **Analysis Flow**: Execution Results → Graph Rebuild → Risk Re-assessment → Diff Generation
8. **Results Flow**: Semantic Diff → Explanation Generation → Results Presentation
9. **Export Flow**: Results Review → Patch Export → Artifact Export → Integration
10. **Node Actions Flow**: One-click Operations → Full Pipeline → Before/After Comparison

### Storage Strategy

- **Postgres Database**: Projects, snapshots, plans, runs, and audit logs using Prisma ORM
- **Redis Cache**: Job queues (BullMQ), session data, and frequently accessed analysis results
- **File System Storage**: Sandbox folders, repository clones, patches, and generated artifacts
- **External APIs**: Gemini API for AI analysis

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis and property reflection to eliminate redundancy, the following properties ensure the system behaves correctly across all inputs:

### Property 1: Repository URL Validation and Submission
*For any* submitted Git repository URL, the system should validate the format and create a project entry for processing.
**Validates: Requirements 1.2, 1.3, 1.4, 1.5**

### Property 2: Repository Ingestion Completeness
*For any* submitted Git repository URL, the system should successfully clone it to a sandbox, detect its technology stack, and create a complete RepoSnapshot.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

### Property 3: Workspace State Transitions
*For any* ingested repository, the workspace should properly transition through states (GRAPH → PLAN → RUNNING → RESULTS) based on user actions and system events.
**Validates: Requirements 3.6**

### Property 4: React Flow Graph Generation
*For any* completed repository analysis, the system should generate a React Flow compatible graph with proper node types (ProjectNode, ModuleNode, FileNode, RiskNode) and edge relationships.
**Validates: Requirements 3.1, 3.2**

### Property 5: Node Interaction and Panel Display
*For any* graph node click, the system should display the NodePanel with appropriate context, metadata, and available actions based on node type.
**Validates: Requirements 3.3, 4.1, 4.2**

### Property 6: Plan Generation from Node Actions
*For any* node action request with optional user intent, the system should generate a deterministic repair plan with ordered steps, affected files, and rationale.
**Validates: Requirements 4.3, 4.4, 5.1, 5.2**

### Property 7: Plan Review and Approval Workflow
*For any* generated repair plan, the system should display the PlanViewer with complete plan details and provide clear approval/rejection options.
**Validates: Requirements 6.1, 6.2, 6.3**

### Property 8: Sandboxed Execution Isolation
*For any* approved repair plan, execution should occur in an isolated sandbox folder with proper build, test, and verification processes.
**Validates: Requirements 7.1, 7.2, 7.4, 7.5**

### Property 9: Execution Progress Monitoring
*For any* running execution, the system should display real-time progress through RunStatus component with collapsible logs and status indicators.
**Validates: Requirements 7.3**

### Property 10: Comprehensive Results Analysis
*For any* completed execution, the system should generate semantic diffs, risk delta summaries, and explanatory analysis through DiffResults component.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

### Property 11: Patch Export and Artifact Creation
*For any* successful modification, the system should provide patch export functionality and artifact generation through PublishActions component with confirmation dialogs.
**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5**

### Property 12: Artifact Export and Governance
*For any* completed run, the system should support exporting architecture maps, risk registers, patches, and compliance reports with full audit trails.
**Validates: Requirements 9.4, 9.5**

### Property 13: One-Click Node Operations
*For any* node action (refactor, harden, add-tests), the system should execute the complete pipeline (CREATE_PLAN → APPLY_PLAN → VERIFY_RUN → DIFF_RUN) with progress visibility.
**Validates: Requirements 10.1, 10.2, 10.3, 10.4, 10.5**

### Property 14: Demo Mode Orchestration
*For any* demo request, the system should execute the full end-to-end pipeline and provide timeline playback capabilities for demonstration purposes.
**Validates: Requirements 11.1, 11.2, 11.3, 11.4, 11.5**

### Property 15: Pipeline Job Reliability
*For any* queued pipeline job, the system should maintain proper traceId logging, progress tracking, and error handling through the BullMQ job system.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

### Property 16: Error Handling and Recovery
*For any* system failure (ingestion, build, test), the system should provide clear error messages, maintain state consistency, and offer appropriate recovery options.
**Validates: Requirements 2.5, 7.4**

### Property 17: Concurrent URL Processing Support
*For any* multiple simultaneous requests, the system should handle concurrent repository URL processing through proper job queuing and resource management.
**Validates: Requirements 5.5**

### Property 18: Project Session Management
*For any* project session, the system should maintain proper state and provide access to repository analysis and modifications.
**Validates: Requirements 1.1, 1.4**

## Error Handling

The system implements comprehensive error handling across all components:

### Repository Access Errors
- **Invalid URLs**: Clear validation messages with format examples
- **Inaccessible Repositories**: Clear error messages for private or non-existent repositories
- **Network Failures**: Retry mechanisms with exponential backoff
- **Repository Size Limits**: Clear size restrictions and alternative approaches

### Analysis Errors  
- **Unsupported Languages**: Graceful degradation with partial analysis
- **Corrupted Files**: Skip corrupted files with detailed reporting
- **AI Service Failures**: Fallback to rule-based analysis where possible
- **Memory Constraints**: Chunked processing for large repositories

### Execution Errors
- **Build Failures**: Automatic rollback with detailed error reporting
- **Test Failures**: Partial rollback options with failure analysis
- **Sandbox Failures**: Clean environment recreation with state preservation
- **Permission Errors**: Clear guidance on required permissions

### User Interface Errors
- **Network Connectivity**: Offline mode with cached data
- **Browser Compatibility**: Progressive enhancement with fallbacks
- **Session Timeouts**: Automatic session extension with user notification
- **Data Corruption**: Automatic data validation and repair

## Testing Strategy

The system employs a dual testing approach combining unit tests for specific scenarios and property-based tests for comprehensive coverage:

### Unit Testing Approach
Unit tests focus on:
- **Specific Examples**: Concrete test cases demonstrating correct behavior
- **Edge Cases**: Boundary conditions and unusual inputs
- **Error Conditions**: Specific failure scenarios and recovery mechanisms
- **Integration Points**: Component interaction and data flow validation

### Property-Based Testing Approach
Property tests validate universal behaviors using the fast-check library for JavaScript/TypeScript with Jest:
- **Minimum 100 iterations** per property test to ensure comprehensive input coverage
- **Generated test data** representing realistic repository structures, user inputs, and workspace states
- **Custom generators** for domain-specific data (React Flow graphs, repair plans, sandbox environments)
- **Shrinking capabilities** to find minimal failing examples when properties fail
- **Deterministic replay** using seeds for reproducible test failures

### Property Test Configuration
Each property-based test must:
- Reference its corresponding design document property
- Use the tag format: **Feature: repository-intelligence-system, Property {number}: {property_text}**
- Run with at least 100 iterations to ensure statistical confidence
- Include custom generators for:
  - GitHub repository metadata and structures
  - React Flow node and edge configurations
  - Repair plans with various complexity levels
  - Workspace state transitions and user interactions
  - Sandbox execution environments and results

### Test Coverage Requirements
- **Unit Tests**: 90% code coverage for critical paths (components, services, utilities)
- **Property Tests**: 100% coverage of correctness properties
- **Integration Tests**: End-to-end workflow validation through workspace state transitions
- **E2E Tests**: Full user journey testing from authentication to PR creation

### Continuous Testing
- **Pre-commit hooks**: Run fast unit tests, linting, and type checking
- **CI/CD pipeline**: Full test suite including property tests and integration tests
- **Staging environment**: Integration tests with real GitHub repositories and sandboxed execution
- **Production monitoring**: Continuous validation of system properties and performance metrics