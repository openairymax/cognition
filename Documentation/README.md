# cognition 子仓文档索引

> **子仓定位**：AirymaxOS 认知循环 —— 三相事件循环（用户态）+ Thinkdual
> 双模式判定。0.0.5 不提供内核侧 kthread 循环，判据见
> [coreloopthree.md](coreloopthree.md) §2。

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

License: GPL-2.0-only

---

## 文档清单

### 已有文档

| 文档 | 说明 |
|------|------|
| [coreloopthree.md](coreloopthree.md) | 三阶段模型与内核侧移出判据 |
| [cognition-flow.md](cognition-flow.md) | 三相事件循环与双系统分支 |
| [thinkdual.md](thinkdual.md) | Thinkdual 评分与模式判定 |

### 不在本版范围

LLM 推理调度、GPU/NPU 调度、Wasm 沙箱在本仓内没有对应目录与实现，
不在 0.0.5 范围。文档随实现同批提交，不预先占位。

## 相关文档

- [07-directory-structure.md](../../../docs/AirymaxOS/10-architecture/07-directory-structure.md) §4.5 — cognition 子仓完整目录结构
- [cognition_types.h](../../kernel/include/uapi/linux/airymax/cognition_types.h) — [SC] 认知类型契约
- 顶层 [CONTRIBUTING.md](../CONTRIBUTING.md) — cognition 子仓贡献指南
