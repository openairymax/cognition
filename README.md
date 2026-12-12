**Language:** English | [简体中文](README_zh.md)

# cognition — agentrt-linux (AirymaxOS) Cognition

[![Version](https://img.shields.io/badge/version-0.0.5-5a6b7e)](https://atomgit.com/openairymax/cognition)
[![License](https://img.shields.io/badge/license-AGPL--3.0+Apache--2.0-4a90d9)](LICENSE)

> Cognition subsystem of [agentrt-linux (AirymaxOS)](https://atomgit.com/openairymax/agentrt-linux) — the AI Agent Operating System.
> One of the leaf repositories aggregated by the [agentrt-linux](https://atomgit.com/openairymax/agentrt-linux) management repo.
> Shares the `cognition_types.h` contract with the Airymax `coreloopthree` model.

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

---

## Positioning

The **cognition** leaf repository holds the cognitive loop of AirymaxOS. In
0.0.5 the loop runs in user space: `airy-cogflow` drives percept → think →
act as a sequence of events, and `airy-thinkdual` decides FAST or SLOW from
one complexity score and one policy table.

A kernel-side kthread loop is **not** part of 0.0.5. The kernel exports no
symbols to out-of-tree modules, so such a module could only fabricate its own
input events; it has been removed rather than kept as a placeholder. The
criteria for bringing it back are written down in
[Documentation/coreloopthree.md](Documentation/coreloopthree.md) §2–§3.

## Core Responsibilities

- **Cognition Flow** (`flow/`) — percept/think/act event loop; System 1
  single-node fast path, System 2 plan, guard, execute, compensate, memory,
  feedback; binary `airy-cogflow`.
- **Thinkdual** (`thinkdual/`) — complexity score, mode decision and policy
  thresholds; binary `airy-thinkdual`.
- **`[SC]` consumer** — reads `cognition_types.h` (phase, mode and policy
  enums) from its single physical host under
  `kernel/include/uapi/linux/airymax/`.

LLM inference scheduling, GPU/NPU dispatch and Wasm sandboxes are not
implemented in this repository and are out of 0.0.5 scope.

## Relationship with Airymax `coreloopthree`

The three-phase model, the mode enums and the policy vocabulary are shared
with the user-space `coreloopthree` of the Airymax runtime through
`cognition_types.h`, so both sides read the same contract. The
implementation here is independent: no code is copied from the runtime, and
mode thresholds live in one place (`td_policy.c`).

## Document & File List

```
cognition/
├── README.md           # This file (English)
├── README_zh.md        # Chinese translation
├── CONTRIBUTING.md     # Duties, build, style, review
├── Documentation/      # coreloopthree, cognition-flow, thinkdual
├── flow/               # airy-cogflow
├── thinkdual/          # airy-thinkdual
├── LICENSE             # AGPL-3.0 + Apache-2.0 dual license
├── NOTICE              # Copyright, trademark and third-party notices
├── MAINTAINERS
└── .github/
```

## CI Status

Cognition changes are covered by two paths:

| Path | Scope |
|------|-------|
| management-repository workflows | submodule integrity, `[SC]` dual CI, nightly soak, release SBOM |
| `ci/ci.sh cognition-flow` | builds both binaries with `-Werror`, runs ctest, exercises FAST/SLOW paths and the guard rules |

## Development Guide

- **DCO**: every commit must be `Signed-off-by` (`git commit -s`).
- **Commit prefix**: `cognition:`; `cognition: cf:` and `cognition: td:` for
  the two components.
- **Code style**: C — tab-8, 80 cols (`.clang-format`); the `cognition-flow`
  gate builds both binaries with `-Werror` and runs their ctest suites.
- **`[SC]` changes**: edits to `cognition_types.h` require dual CI
  (agentrt-linux `sc-dual-ci.yml` + agentrt mirror PR) and L1+L3 approval per
  OS-IRON-014.
- **Function prefix**: `airy_*`.

## Upstream & Downstream

- **Upstream** — `kernel` (`cognition_types.h`, phase-notify syscall 551);
  `memory` (L1 memory writes from the act phase).
- **Downstream** — `services` (exposes the loop to user space); agent
  applications built on the cognition engine.

## License

Dual-licensed under **AGPL v3 + Apache 2.0** (SPDX: `AGPL-3.0-or-later OR Apache-2.0`).
See [LICENSE](LICENSE) for the full text.

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.
