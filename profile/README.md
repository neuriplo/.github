# Neuriplo

GPU-first AI inference serving ecosystem: task contracts, backend execution,
first-party inference runtime, local and remote applications, browser operator
UI, KServe V2 client and runtime, and video/image sources.

## Start Here

- [Platform control plane](https://github.com/neuriplo/neuriplo-platform):
  architecture, ADRs, cross-repository contracts, compatibility matrix, and
  integration evidence.
- [Platform documentation](https://neuriplo.github.io/neuriplo-platform/):
  browsable architecture, contracts, roadmap, and runbooks.

## Repositories

| Repository | Role |
|---|---|
| [neuriplo-platform](https://github.com/neuriplo/neuriplo-platform) | Architecture control plane, contracts, versions, and integration tests |
| [neuriplo-tasks](https://github.com/neuriplo/neuriplo-tasks) | Task contracts, preprocessing, postprocessing, and result types |
| [neuriplo](https://github.com/neuriplo/neuriplo) | GPU-first backend abstraction and execution |
| [nert](https://github.com/neuriplo/nert) | Experimental dependency-free ONNX inference runtime |
| [neuriplo-infer](https://github.com/neuriplo/neuriplo-infer) | Local and remote inference application layer |
| [neuriplo-ui](https://github.com/neuriplo/neuriplo-ui) | Browser operator application and local API adapter |
| [neuriplo-kserve-client](https://github.com/neuriplo/neuriplo-kserve-client) | Standalone KServe V2 / Open Inference Protocol client |
| [neuriplo-kserve-runtime](https://github.com/neuriplo/neuriplo-kserve-runtime) | KServe-compatible serving runtime |
| [neuriplo-track](https://github.com/neuriplo/neuriplo-track) | Tracking application built on the Neuriplo stack |

The `videocapture` source layer and `tritonic` Triton deployment examples remain
maintained under the `olibartfast` account.
