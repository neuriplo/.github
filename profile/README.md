# Neuriplo

GPU-first AI inference serving ecosystem: task contracts, backend execution,
first-party inference runtime, local and remote applications, browser operator
UI, and KServe V2 client and runtime.

## Start Here

- **Run it:** [neuriplo-infer](https://github.com/neuriplo/neuriplo-infer) is the
  end-to-end local and remote inference application and the main entry point for
  users.
- **Build on it or contribute:** [neuriplo-platform](https://github.com/neuriplo/neuriplo-platform)
  holds the architecture, ADRs, cross-repository contracts, compatibility
  matrix, and integration evidence. Read the
  [documentation site](https://neuriplo.github.io/neuriplo-platform/) for the
  full picture.

## Architecture

```mermaid
flowchart TD
  User([User])

  subgraph Apps[Applications]
    UI["neuriplo-ui<br/>browser operator UI"]
    Infer["neuriplo-infer<br/>local and remote inference"]
    Track["neuriplo-track<br/>video tracking"]
  end

  subgraph Remote[Remote serving]
    Client["neuriplo-kserve-client<br/>KServe V2 client"]
    Runtime["neuriplo-kserve-runtime<br/>batching, scheduling, multi-GPU"]
  end

  subgraph Local[Local execution, in-process]
    Tasks["neuriplo-tasks<br/>task contracts, pre- and postprocessing"]
    Core["neuriplo<br/>backend abstraction"]
    Nert["nert<br/>ONNX runtime (experimental)"]
  end

  Video["videocapture<br/>(optional, external: olibartfast)"]
  Platform[["neuriplo-platform<br/>contracts, versions, evidence"]]

  User --> UI
  User --> Infer
  User --> Track
  UI -->|local API| Infer

  Infer -->|local path| Core
  Infer -->|remote path| Client
  Infer --> Tasks
  Infer -.->|optional| Video
  Track --> Tasks
  Track --> Core

  Client ==>|"HTTP / gRPC"| Runtime
  Runtime -->|server-side| Tasks
  Runtime -->|server-side| Core
  Core --> Nert

  Platform -.->|governs| Apps
  Platform -.-> Remote
  Platform -.-> Local

  classDef external stroke-dasharray: 4 3
  classDef experimental stroke-dasharray: 2 2
  class Video external
  class Nert experimental
```

## Repositories

| Layer | Repository | Role | Maturity | Use this if... |
|---|---|---|---|---|
| Application | [neuriplo-infer](https://github.com/neuriplo/neuriplo-infer) | Local and remote inference application layer | Stable | You want to run inference locally or against a remote endpoint |
| Governance | [neuriplo-platform](https://github.com/neuriplo/neuriplo-platform) | Architecture control plane, contracts, versions, and integration tests | Stable | You are contributing cross-repo changes or checking compatibility |
| Contracts | [neuriplo-tasks](https://github.com/neuriplo/neuriplo-tasks) | Task contracts, preprocessing, postprocessing, and result types | Stable | You need reusable computer vision task semantics |
| Execution | [neuriplo](https://github.com/neuriplo/neuriplo) | GPU-first backend abstraction and execution | Stable | You are integrating or selecting an inference backend |
| Runtime | [nert](https://github.com/neuriplo/nert) | Experimental dependency-free ONNX inference runtime | Experimental | You want to evaluate the lightweight first-party ONNX path |
| Operator UI | [neuriplo-ui](https://github.com/neuriplo/neuriplo-ui) | Browser operator application and local API adapter | Incubating | You want a browser workflow over local inference |
| Protocol client | [neuriplo-kserve-client](https://github.com/neuriplo/neuriplo-kserve-client) | Standalone KServe V2 / Open Inference Protocol client | Stable | You need an HTTP/gRPC KServe client without the serving stack |
| Serving | [neuriplo-kserve-runtime](https://github.com/neuriplo/neuriplo-kserve-runtime) | KServe-compatible serving runtime | Stable | You need batching, scheduling, or multi-GPU serving |
| Vertical app | [neuriplo-track](https://github.com/neuriplo/neuriplo-track) | Video tracking application built on the Neuriplo stack | Incubating | You want a tracking workflow built on the ecosystem |

