---
name: tl-autodl-architecture-registry
description: Repository-specific guidance for the Transfer-Learning syntax-only validator consumer. Use when changing or reviewing its GitHub Actions caller, validator integration, or documentation.
---

# tl-autodl-architecture-registry

## Repository role

Treat `photon-atom-bot/tl-autodl-architecture-registry` as a thin consumer of the reusable Transfer-Learning validator `tl-autodl-architecture-registry`, not as the implementation of that validator. Its README names upstream source `Transfer-Learning/python/autodl/architecture_registry.py` at commit `400dfc0533c7026a6927762a875cdf8aa2b67516` and describes the check as `python -m py_compile` only. The stated check compiles syntax/bytecode; it does not import the file, execute a function, or establish runtime behavior. The repository is associated with npm package `@alexandrepedrosaai/tl-autodl-architecture-registry`; do not infer package APIs or behavior from that identifier.

## Workflow

1. Read `README.md` and inspect only the relevant caller under `.github/workflows/` before editing. Confirm the current files and references rather than assuming the README's state is unchanged.
2. Keep validation aligned with the documented syntax-only purpose. Do not turn a syntax check into imports, runtime tests, behavior claims, or hardware validation.
3. Preserve the dispatch safeguards documented by the repository: the caller is limited to `workflow_dispatch` until the owner publishes `.github/workflows/transfer-learning-validation-suite.yml`; the README describes `@main` as provisional and says to replace it with the immutable SHA of the commit containing the suite before the first dispatch. Re-check these facts against current repository/upstream documentation before changing them; do not dispatch merely to verify a change.
4. Make the smallest consumer-side change that meets the request. Avoid inventing upstream interfaces, inputs, outputs, or implementation details; consult authoritative current documentation when an integration detail is missing.
5. Verify statically and proportionately: inspect the diff, check relevant workflow YAML syntax if a suitable parser is available, and check documentation for consistency. Run `python -m py_compile` only when explicitly useful and safe for the requested syntax check; report it as syntax/bytecode compilation, never as runtime or functional validation.

## Boundaries and reporting

- Keep changes within this consumer unless the request explicitly authorizes upstream work. Do not perform a broad code audit based on the shallow repository description.
- For syntax-only consumers, keep verification syntax/static; do not imply runtime, behavioral, integration, or hardware validation.
- For benchmark or performance requests, do not launch expensive workloads or anything that may affect hardware/resources unless explicitly asked. Prefer explaining the static evidence available and request explicit authorization before such execution.
- In the final report, identify the changed files, the exact static checks performed and their results, and relevant evidence such as the README statement or workflow reference. State what was not run and any unresolved upstream or documentation limitation; distinguish verified facts from assumptions.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
