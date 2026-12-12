# CoreLoopThree — 三阶段认知循环（设计说明）

> **子仓**：`cognition/`
> **本版实现**：用户态 `flow/`（`airy-cogflow`）与 `thinkdual/`
> **内核侧实现**：0.0.5 不提供，`coreloopthree/` 与 `cognition/Kbuild`
> 已移出
> **[SC] 依赖**：`kernel/include/uapi/linux/airymax/cognition_types.h`
> **设计文档**：`docs/AirymaxOS/10-architecture/07-directory-structure.md` §4.5

Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

License: GPL-2.0-only

---

## 1. 三阶段模型

认知过程划分为三个阶段，这一模型在所有实现形态下不变：

| 阶段 | 枚举 | 职责 |
|------|------|------|
| 感知 | `AIRY_COG_PERCEPT` | 观察环境，采集 sensor / ipc / agent 任务输入 |
| 思考 | `AIRY_COG_THINK` | 推理与规划，按 FAST / SLOW 选择推理深度 |
| 行动 | `AIRY_COG_ACT` | 执行动作，调用 action 子系统或输出反馈 |

0.0.5 的这一模型由用户态 `airy-cogflow` 落地：三相按序推进，每次运行
以 `submit` 开头、`done` 或 `abort` 结尾；System 1 走单节点快路径，
System 2 完成规划、深度与权限守卫、执行、补偿、至多重试一次、记忆与
反馈。模式判定复用 `airy-thinkdual` 的 `td_decide()`，三方（模式、
复杂度、守卫）都不自立阈值。相位通知仍可经系统调用 551 记入内核，
内核只做记录，不做决策。

## 2. 内核侧循环为何不在本版

0.0.5 曾保留一份 out-of-tree 模块 `coreloopthree/airy_clt.ko`：kthread
加 kfifo，PERCEPT 阶段从静态计数器造事件，THINK 只置标志位，ACT 只
打印调试信息。它不构成实现，原因有三条，都不是工程量问题：

1. 内核不向任何 Airymax 模块导出符号。`kernel/` 与 `security/` 内没有
   一条 `EXPORT_SYMBOL` 带 airy 或 cog 前缀，out-of-tree 模块拿不到
   故障环、token 计量与调度钩子的任何入口。
2. 事件源全在内核树内。真正产生认知输入的是 LSM 钩子、调度策略与
   A-UEF 环，模块在树外无法注册，只能自造事件。
3. 系统调用 551 自身写明「CoreLoopThree sequence belongs to module F
   kthread, which this release does not implement」：本版的内核侧只
   记录相位，不驱动循环。

保留一个只会自造事件、不进任何构建、不被任何门禁编译的模块，等于把
「未实现」包装成「已实现」，比缺项更难发现。故按范围问题处理：移出
本版并在本文件写明判据，不在完整性册里留一条恒为假的「已实现」。

## 3. 恢复内核侧循环的前提

以下三条同时成立才值得重开，缺一条都会退回自造事件：

1. 内核树内的 `kernel/kernel/obs/` 或 `security/` 导出认知事件源，
   并给出 ABI 版本；
2. 顶层 `Kbuild` 与打包配方把模块纳入同批构建，门禁能编译并加载它；
3. 有真实消费者：`macro_d` 或 `airy-cogflow` 从模块取走事件，而不是
   模块自己数自己。

在此之前，认知循环的实现位置是用户态，`cognition/flow` 的三相事件
序列就是可验证的事实。

## 4. 与 Thinkdual 的协同

FAST 与 SLOW 的判定在 `thinkdual/`：`td_score.c` 算复杂度，`td_policy.c`
给阈值与守卫上限，`td_decide()` 出模式。`flow/` 只决定拿到模式之后做
什么。两处共用同一份 `cognition_types.h` 枚举，不再各写一个阈值表。

## 5. 变更历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.1.1 | 2026-07-20 | 初始最小可编译实现：kthread + kfifo + 三阶段循环 |
| 0.0.5 | 2026-12-12 | 移出内核侧模块与顶层 Kbuild；本文件改为设计说明，写明移出判据与恢复前提 |
