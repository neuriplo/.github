# Neuriplo

GPU-first AI inference serving ecosystem: task contracts, backend execution,
first-party inference runtime, local and remote applications, browser operator
UI, KServe V2 client and runtime, and video/image sources.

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
  User[User] --> Infer[neuriplo-infer]
  User --> UI[neuriplo-ui]
  UI --> Infer
  Track[neuriplo-track] --> Infer
  Infer --> Tasks[neuriplo-tasks]
  Infer --> Core[neuriplo]
  Infer --> Capture[videocapture]
  Infer --> Client[neuriplo-kserve-client]
  Client --> Runtime[neuriplo-kserve-runtime]
  Runtime --> Tasks
  Runtime --> Core
  Core --> Nert[nert]
  Platform[neuriplo-platform] -. governs contracts and versions .-> Tasks
  Platform -. governs contracts and versions .-> Core
  Platform -. governs contracts and versions .-> Runtime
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

