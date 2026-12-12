# 贡献指南 - cognition 子仓（认知子系统）

> **治理依据**：[`docs/AirymaxOS/50-engineering-standards/07-maintainers-and-governance.md`](https://github.com/openairymax/docs/blob/main/AirymaxOS/50-engineering-standards/07-maintainers-and-governance.md)
> **开发流程**：[`docs/AirymaxOS/50-engineering-standards/05-development-process.md`](https://github.com/openairymax/docs/blob/main/AirymaxOS/50-engineering-standards/05-development-process.md)

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

License: GPL-2.0-only

---

## 1. 子仓职责

cognition 子仓负责 AirymaxOS 的认知循环，0.0.5 只有两个组件：

- **Cognition Flow**（`flow/`）：三阶段认知循环（percept → think → act），
  System 1 快路径与 System 2 慢路径，产物 `airy-cogflow`
- **Thinkdual**（`thinkdual/`）：复杂度评分与模式判定，产物
  `airy-thinkdual`

三阶段模型与内核侧 kthread 的关系见
[Documentation/coreloopthree.md](Documentation/coreloopthree.md)：0.0.5
不提供内核侧循环，循环的实现位置是用户态。

### IRON-9 主层

- `[IND]`：全部组件均为 agentrt-linux 专属实现

## 2. 开发环境要求

- **C 标准**：GNU C11
- **编译器**：gcc ≥ 11 或 clang ≥ 14
- **构建系统**：CMake ≥ 3.16
- **内核头**：通过 `-idirafter ../kernel/include/uapi` 引用 [SC] 头文件

### [SC] 头文件引用约束（OS-IRON-014）

- [SC] 头文件**唯一物理宿主**：`../kernel/include/uapi/linux/airymax/`
- 本子仓按 `<linux/airymax/...>` 引用，**禁止物理副本**：
  ```cmake
  target_compile_options(<target> PRIVATE
      -idirafter "${CMAKE_CURRENT_SOURCE_DIR}/../kernel/include/uapi")
  ```
  `-idirafter` 把源码树排在系统目录之后，`linux/types.h` 等仍取系统
  副本，避免与 `__EXPORTED_HEADERS__` 的约束冲突。

## 3. 构建命令

```bash
cmake -S cognition/flow      -B build-flow
cmake -S cognition/thinkdual -B build-td
cmake --build build-flow
cmake --build build-td
```

两个产物：`airy-cogflow`（`flow/`）与 `airy-thinkdual`（`thinkdual/`）。
数据面与守卫由门禁 `cognition-flow` 覆盖，不另设本地脚本。

## 4. 代码规范

### 4.1 C 代码风格

- **OS-STD-FMT-001**：Tab-8 缩进（由 `.clang-format` 强制）
- **OS-STD-FMT-002**：80 列硬限制
- **GPL-2.0-only**：所有 `.c` / `.h` 文件必须包含 `SPDX-License-Identifier: GPL-2.0-only`
- **版权头**：`Copyright (c) 2025-2026 SPHARX Ltd.`

### 4.2 认知阶段常量（[SC] cognition_types.h）

| 阶段 | 枚举 | 说明 |
|------|------|------|
| 感知 | `AIRY_COG_PERCEPT` | 观察环境 |
| 思考 | `AIRY_COG_THINK` | 推理与规划 |
| 行动 | `AIRY_COG_ACT` | 执行动作 |

| 模式 | 枚举 | 说明 |
|------|------|------|
| 快模式 | `AIRY_THINK_FAST` | 模式识别，低延迟 |
| 慢模式 | `AIRY_THINK_SLOW` | 深度推理，高质量 |

## 5. 提交规范

### 5.1 DCO 签名

```bash
git commit -s
```

### 5.2 提交信息格式

```
cognition: 简短描述（≤72 字符）

详细说明 what 和 why，72 字符换行。

Signed-off-by: Your Name <your.email@example.com>
```

### 5.3 子系统前缀

| 前缀 | 范围 |
|------|------|
| `cognition:` | cognition/ 子仓整体 |
| `cognition: cf:` | Cognition Flow 三相循环 |
| `cognition: td:` | Thinkdual 评分与模式判定 |

## 6. 分支策略

- **开发分支**：`feature/official-hubs-01`
- PR 目标分支：`feature/official-hubs-01`

## 7. 测试要求

- **OS-STD-TEST-***：所有变更必须包含或更新测试
- 单元测试：随组件放在 `flow/tests/`、`thinkdual/tests/`，由 ctest 驱动
- 数据面与守卫：由门禁 `ci/ci.sh cognition-flow` 覆盖

## 8. 审查流程

1. 向 `feature/official-hubs-01` 提交 PR
2. CI 运行：SSoT 校验 + CMake 构建（`-Werror`）+ ctest + 门禁
   `cognition-flow`
3. 至少一名维护者审批
4. Squash-merge

## 9. 报告问题

- **Bug**：在 [cognition issues](https://github.com/openairymax/cognition/issues) 提交
- **设计讨论**：使用管理仓的 GitHub Discussions
