# Analysis of Integration Framework

### 0. High level view
* **Components:**
    *   **Workflow Engine (`packages/core/execution-engine`)**: The heart of the system. `WorkflowExecute` class orchestrates the execution of nodes. It manages the execution stack, data passing, and error handling.
    *   **Node Loader (`packages/core/nodes-loader`)**: Responsible for discovering and loading nodes and credentials. It supports loading from built-in packages, NPM packages, and custom directories. Key classes: `PackageDirectoryLoader`, `CustomDirectoryLoader`.
    *   **Nodes Library (`packages/nodes-base`)**: Contains the standard set of integration nodes (e.g., HTTP Request, AWS, etc.). These serve as reference implementations.
    *   **Workflow Interface (`packages/workflow`)**: Defines the core interfaces (`INodeType`, `IExecuteFunctions`, `INodeExecutionData`) that contractually bind the engine and the nodes.
    *   **CLI / Server (`packages/cli`)**: The entry point that initializes the `LoadNodesAndCredentials` process and starts the execution loop (either directly or via workers).

*   **Orchestration:**
    *   **Life of an execution:**
        1.  **Initialization**: `WorkflowExecute.run()` is called with a workflow definition. It finds the start node(s) and initializes the `nodeExecutionStack`.
        2.  **Execution Loop**: `processRunExecutionData()` enters a loop that continues as long as `nodeExecutionStack` is not empty.
        3.  **Node Preparation**: The engine pops a node from the stack (`executionData`). It calls `ensureInputData()` to check if all required inputs from upstream nodes are available. If not, the node is pushed back (or waiting logic is triggered).
        4.  **Execution**: `runNode()` is called. It determines the node type and calls the appropriate method:
            *   For custom/integration nodes: `nodeType.execute(executeFunctions)`.
            *   For polling/trigger nodes: `nodeType.poll()` or `nodeType.trigger()`.
        5.  **Integration Node Execution (e.g., HTTP Request)**:
            *   The node's `execute` method runs.
            *   It accesses inputs via `this.getInputData()`.
            *   It reads parameters via `this.getNodeParameter()`.
            *   It performs the external action (e.g., HTTP call).
            *   It returns `INodeExecutionData[][]` (an array of output items for each output connection).
        6.  **Post-Processing**: The engine receives the output, updates `runData`, and identifies children nodes connected to the outputs. These children are added to `nodeExecutionStack`.
        7.  **Completion**: The loop finishes when the stack is empty.

### 1. Extension Points Analysis
*   **Interface Identification:**
    *   **`INodeType`**: The primary interface for an integration node (defined in `packages/workflow/src/interfaces.ts`).
        *   `description`: Metadata (name, icon, properties/params).
        *   `execute?`: Main entry point for action nodes. `(this: IExecuteFunctions) => Promise<INodeExecutionData[][]>`.
        *   `poll?`: For polling triggers.
        *   `trigger?`: For push triggers.
        *   `webhook?`: For webhook handlers.
    *   **`IVersionedNodeType`**: Wrapper for supporting multiple versions of a node.

*   **Registration Mechanism:**
    *   **NPM Packages**: The engine scans `node_modules`. It looks for `package.json` files containing an `n8n` key.
        *   `n8n.nodes`: Array of paths to node files (e.g., `dist/nodes/MyNode.node.js`).
        *   `n8n.credentials`: Array of paths to credential definitions.
    *   **Community Nodes**: A subset of NPM packages identified by:
        *   Package name starting with `n8n-nodes-`.
        *   `package.json` keyword `n8n-community-node-package`.
        *   Loaded via `LoadNodesAndCredentials` in `packages/cli` which uses `LazyPackageDirectoryLoader`.
    *   **Custom Directory**: The `CustomDirectoryLoader` scans a specific directory (e.g., `~/.n8n/custom`) for files ending in `.node.js` and `.credentials.js`.
    *   **Dynamic Loading**: Nodes are loaded at startup. The `LoadNodesAndCredentials` utility in `packages/cli` orchestrates this.

*   **Documentation & Discovery:**
    *   **Community Docs (Codex)**: Nodes can define a `codex` property in `INodeTypeDescription` (Type: `CodexData`).
        *   This metadata maps nodes to categories, subcategories, and external resources.
        *   `resources` field allows linking to `primaryDocumentation` and `credentialDocumentation`.
    *   **Documentation URL**: `documentationUrl` in `INodeTypeBaseDescription` points to external documentation.

### 2. Data Flow Analysis
*   **Payload Structure:**
    *   **Input**: `execute()` does not take arguments directly. Instead, `this.getInputData()` returns `INodeExecutionData[]`.
        *   `INodeExecutionData`: `{ json: IDataObject, binary?: IBinaryKeyData, pairedItem?: ... }`.
    *   **Output**: `Promise<INodeExecutionData[][]>`. The outer array corresponds to the node's output connections (e.g., "Main", "Error"). The inner array is the list of items passed to the next node.

*   **Context Propagation:**
    *   **`IExecuteFunctions`**: The context object bound to `this` in `execute()`. It provides methods to access:
        *   **Workflow Data**: `getWorkflow()`, `getExecutionId()`.
        *   **Node Data**: `getNode()`, `getNodeParameter()`.
        *   **Helpers**: `helpers` object (HTTP requests, binary data handling).
    *   **Metadata**: `INodeExecutionData` contains `pairedItem` to trace data lineage.
    *   **Global Context**: `IWorkflowExecuteAdditionalData` (internal) holds global state like `hooks`, `userId`, and `variables`, propagated via the execution engine but abstracted from the node developer.

### 3. Runtime considerations
*   **Isolation:**
    *   **Process Model**: Nodes run in the **same process** as the workflow engine (Node.js event loop).
    *   **Impact**: A crash (uncaught exception) in a custom node can crash the entire n8n instance (or the worker process). An infinite loop in a node will block the event loop, freezing the engine.
    *   **Mitigation**: `vm` module is used in `loadClassInIsolation` for loading the class definition, but execution happens in the main context. There is no strict memory or CPU isolation per node execution.

*   **Observability:**
    *   **Hooks**: The engine runs lifecycle hooks: `nodeExecuteBefore`, `nodeExecuteAfter`. These can be used to log start/end times and status.
    *   **Error Reporting**: `ErrorReporter` captures errors. Nodes are encouraged to throw `NodeOperationError` or `NodeApiError` which are handled gracefully by the engine (logged, execution stopped or error branch taken).
    *   **UI Feedback**: `sendMessageToUI` allows nodes to send progress updates (e.g., "Processing page 3...").

*   **Limitations:**
    *   **Data Size**: All data (`INodeExecutionData`) is typically held in memory. Large binary files can be handled as streams or references, but improper handling by custom nodes can lead to OOM. `pnpm build` instructions emphasize redirecting output, hinting at log verbosity limitations.
    *   **Real-time**: The engine is event-driven but not hard real-time. JS event loop latency applies.
    *   **Batching**: Nodes like `SplitInBatches` exist, but the engine itself doesn't automatically batch execution across nodes; it passes arrays of items.

*   **Scalability:**
    *   **Vertical**: Limited by the single Node.js process (CPU/Memory).
    *   **Queue Mode (Horizontal)**:
        *   Implemented in `packages/cli/src/scaling` using `ScalingService`.
        *   Uses **Bull** (Redis-based queue) to manage execution jobs.
        *   **Main Process**: Enqueues workflow executions (`job-enqueued`).
        *   **Worker Process**: Dequeues and executes jobs (`job-dequeued`). Workers run the same `WorkflowExecute` logic but in a separate process.
        *   This allows distributing the load of multiple workflow executions across multiple worker instances, although a single workflow run is still bound to one worker.
    *   **Discovery**: Loading many nodes (thousands) at startup could increase startup time as `nodes-loader` scans files synchronously/asynchronously.
