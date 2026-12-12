**语言:** [English](README.md) | 简体中文

# agentrt-linux 认知（AirymaxOS Cognition）

[![Version](https://img.shields.io/badge/version-0.0.5-5a6b7e)](https://atomgit.com/openairymax/cognition)
[![License](https://img.shields.io/badge/license-AGPL--3.0+Apache--2.0-4a90d9)](LICENSE)

> [agentrt-linux（AirymaxOS）](https://atomgit.com/openairymax/agentrt-linux)（智能体操作系统）的认知子系统。
> 由 [agentrt-linux](https://atomgit.com/openairymax/agentrt-linux) 管理仓聚合的叶子仓之一。
> 与 Airymax `coreloopthree` 共用 `cognition_types.h` 契约。

---

## 概述

**agentrt-linux 认知（AirymaxOS Cognition）**（`airymaxos-cognition`）承载
AirymaxOS 的认知循环。0.0.5 的循环跑在用户态：`airy-cogflow` 把
感知 → 思考 → 行动推进成一串事件，`airy-thinkdual` 用一份复杂度评分
与一份策略表决定 FAST 或 SLOW。

内核态 kthread 循环**不在** 0.0.5 内。内核不向任何 Airymax 模块导出
符号，这样的模块只能自造输入事件；它已按范围问题移出，而不是留作
占位。恢复它需要满足的前提写在
[Documentation/coreloopthree.md](Documentation/coreloopthree.md) §2–§3。

### 核心职责

- **Cognition Flow**（`flow/`）—— 感知/思考/行动事件循环；System 1
  单节点快路径，System 2 规划、守卫、执行、补偿、记忆与反馈；产物
  `airy-cogflow`
- **Thinkdual**（`thinkdual/`）—— 复杂度评分、模式判定与策略阈值；
  产物 `airy-thinkdual`
- **`[SC]` 消费者** —— 按 `<linux/airymax/...>` 引用
  `kernel/include/uapi/linux/airymax/cognition_types.h` 的阶段、模式与
  策略枚举

LLM 推理调度、GPU/NPU 调度与 Wasm 沙箱在本仓内没有实现，不在 0.0.5
范围。

### 与 Airymax coreloopthree 的关系

三阶段模型、模式枚举与策略词汇与运行时侧 `coreloopthree` 通过
`cognition_types.h` 共享，因此两侧读的是同一份契约。实现相互独立：
不从运行时复制代码，模式阈值只落在 `td_policy.c` 一处。

## 仓库结构（0.0.5）

```
cognition/
├── README.md           # 本文件（英文）
├── README_zh.md        # 中文翻译
├── CONTRIBUTING.md     # 职责、构建、风格与评审
├── Documentation/      # coreloopthree、cognition-flow、thinkdual
├── flow/               # airy-cogflow
├── thinkdual/          # airy-thinkdual
├── LICENSE             # AGPL-3.0 + Apache-2.0 双许可证
├── NOTICE              # 版权、商标与第三方声明
├── MAINTAINERS
└── .github/
```

## 上下游依赖

### 上游

- **agentrt-linux 内核（AirymaxOS Kernel）** — 提供
  `cognition_types.h` 与记录认知阶段的系统调用 551
- **agentrt-linux 内存管理（AirymaxOS Memory）** — 行动阶段写入的 L1
  记忆

### 下游

- **agentrt-linux 服务态（AirymaxOS Services）** — 向用户态暴露认知
  循环的服务层
- **Agent applications** — 构建于认知引擎之上的终端智能体应用

## 分支策略

本叶子仓在 **`feature/official-hubs-01`** 分支上开发。聚合管理仓
`agentrt-linux` 保持在 `main` 分支。

## 许可证

采用 **AGPL v3 + Apache 2.0** 双许可证（SPDX：`AGPL-3.0-or-later OR Apache-2.0`）。完整文本见 [LICENSE](LICENSE)。

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.
