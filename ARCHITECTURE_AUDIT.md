# Architecture Analysis Report: n8n

## 1. The Authoring Experience (Friction Analysis)
* **Identity:** `INodeType`
    * The system defines a custom node via the `INodeType` interface. A node is a TypeScript class that implements this interface, exposing a `description` property and an `execute` (or `poll`/`trigger`/`webhook`) method.
* **Boilerplate Requirement:** "TypeScript Class + Interface Implementation"
    * A developer must create a TypeScript file exporting a class that implements `INodeType`.
    * They must define the `description` (metadata) and implement the `execute` method.
    * Additionally, for discovery, the `package.json` must contain a specific `n8n` object pointing to the compiled node file.
* **Input Definition:** "Custom Internal Schema (INodeProperties)"
    * Inputs are defined in the `description.properties` array.
    * This uses a custom JSON-like structure defined by the `INodeProperties` interface (not standard JSON Schema).
    * Example: `{ displayName: 'My Field', name: 'myField', type: 'string', default: '' }`.

## 2. Discovery & Loading
* **Mechanism:** "Dynamic (Filesystem/Package Scan)"
    * The engine uses a `nodes-loader` module (specifically `PackageDirectoryLoader`) to scan for nodes.
    * It reads the `package.json` of packages (both internal `nodes-base` and community nodes) to find an `n8n` key containing an array of node file paths.
    * It also supports a `CustomDirectoryLoader` for loading individual files from a configured directory.
* **Binding:** "By String ID (Node Type Name)"
    * Users reference the node in the workflow using the `name` defined in the node's `description` (e.g., `"n8n-nodes-base.set"` or just `"set"`).
    * This string ID maps to the loaded class instance in the `nodeTypes` registry.

## 3. The Execution Model (Physics)
* **Isolation Strategy:** "Thread/Shared"
    * Nodes execute within the main Node.js event loop of the engine.
    * While the loader uses the `vm` module (`loadClassInIsolation`) to instantiate the node class with a fresh context, the execution itself (`node.execute()`) happens synchronously (or asynchronously via Promises) in the main process.
    * There is no process-level isolation (no sidecars or separate containers per node execution).
* **Invocation:** "Direct Method Call"
    * The engine (`WorkflowExecute`) directly calls the `execute` method on the loaded node instance: `await nodeType.execute(context)`.
    * Context methods (like `getInputData`) are passed via `this` context or arguments.
* **Payload:** `INodeExecutionData`
    * Data is passed as an array of objects adhering to the `INodeExecutionData` interface.
    * Each object contains a `json` property (for structured data) and an optional `binary` property (for file references).

## 4. Operational Limits
* **Stability Risk:** "High (Blocking Engine)"
    * Because execution occurs in the shared Node.js event loop, a custom node with an infinite loop will freeze the entire workflow engine.
    * An unhandled exception in a node is caught by the engine's execution loop (`WorkflowExecute` try/catch blocks), failing that specific execution but not necessarily crashing the process, although severe errors (like OOM) would crash the engine.
* **Versioning:** "Supported (Multiple Concurrent Versions)"
    * The architecture explicitly supports versioning via `IVersionedNodeType`.
    * A node implementation can define multiple versions (e.g., `version: [1, 2]`) and map them to different implementation classes.
    * Workflows reference specific versions (e.g., `typeVersion: 2`).

## 5. Evidence Summary

| Feature | Implementation Detail | File/Class Evidence |
| :--- | :--- | :--- |
| **Interface** | `INodeType` interface definition | `packages/workflow/src/interfaces.ts` |
| **Discovery** | `PackageDirectoryLoader` scans `package.json` | `packages/core/src/nodes-loader/package-directory-loader.ts` |
| **Isolation** | `executeNode` calls `nodeType.execute` in main loop | `packages/core/src/execution-engine/workflow-execute.ts` |
| **Payload** | `INodeExecutionData` structure | `packages/workflow/src/interfaces.ts` |
