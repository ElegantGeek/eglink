---
name: eglink
description: "V3.2.1 · EG Link 连接调度：只做调度——所有设备连接（组网 / ADB / MT 管理器 MCP）先走 easytier-mesh（前提）连上，再派 adbd / mmcp；装 APK 经连上的 ADB 派 eginstall；定先后、不通时如实报；不抄四个 skill 的内容与步骤。触发词：EG Link、eglink、EG 连接、统一连接、连接调度、连接设备、帮我连一下手机、连不上、连接状态、都连上了吗、装 APK。仅当用户要连设备（组网 / ADB / MT 管理器 MCP）、装 APK 或查连接状态时用；不用于普通网络排障。"
metadata:
  version: "3.2.1"
  category: "workflow"
  tags: "link, connection, dispatch, easytier, adbd, mmcp, eginstall"
  owner: "ElegantGeek"
---

# EG Link

只调度不干活：不写、不抄、不改四个 skill 的内容与步骤；只决定先交给谁、再交给谁。

## 键

- `E` = easytier-mesh
- `D` = adbd
- `I` = eginstall
- `M` = mmcp

## 派活

| 需求 | 通道 |
|---|---|
| 局域网 / 内网 / 组网 | `E` |
| ADB / 无线调试 / 连手机 ADB | `E` → `D` |
| 装 APK / 设备部署 | `E` → `D` → `I` |
| MT 管理器 MCP / `mt_*` | `E` → `M` |

## 流程

1. **先走 `E`**：按 easytier-mesh 的流程把 `E` 走通——`E` 是 `D` / `I` / `M` 的前提。出口：`E` 通 → 第 2 步；不通 / 阻塞 → 如实报，结束。只问“连接状态 / 都通吗” → 第 5 步。
2. **定顺序**：按「派活」定要走的顺序（`E` 已走，从下一段起；装 APK 即 `D` → `I`；多条按表逐行串接）；空 → 结束；判不出 → 问用户并停。出口：顺序已定 → 第 3 步。
3. **逐段转交**：取下一段 skill，读它的 SKILL.md，按它的流程走（它是执行者，一律照它）；它报手机侧服务没开 → 请用户开，不重试。出口：成了 → 还有下一段就回第 3 步，没有 → 第 4 步；不成 → 第 4 步按失败报。
4. **回报**：交给谁、结果如何（多通道逐条列）。出口：结束。
5. **状态总览**：按 `E` → `D` → `M` 顺序，各自看通不通，汇总报。出口：报完结束。

## 红线

- `E` 不通不许派 `D` / `I` / `M`；`D` 不通不许派 `I`。
- 没确认通不说通；一条通 ≠ 其他也通。
