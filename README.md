# eglink
> EG Link 连接调度 skill：只做调度——easytier-mesh 是前提，先走它连上，再派 adbd / mmcp / eginstall / mcp-link

## 功能
- 前提：设备连接先走 easytier-mesh（`E`）走通，再派 adbd（`D`）/ eginstall（`I`）/ mmcp（`M`）；只走 mcp-link（`L`）且无需设备链路时直接派 `L`
- 派活：局域网 / 内网 / 组网 → easytier-mesh；ADB / 无线调试 → easytier-mesh → adbd；装 APK / 设备部署 → easytier-mesh → adbd → eginstall；MT 管理器 MCP / 反编译 / 改手机 APK → easytier-mesh → mmcp；配置 MCP / 接入 MCP / MCP 客户端配置 / 端口校验与档案 → mcp-link（需要先连设备则 easytier-mesh → adbd → mcp-link）
- `M` 唤醒：mmcp 报 MT MCP 连不上 / 拒连 → 经 adbd 连上 ADB → 经 ADB 唤起 MT 管理器 → 回 mmcp 重试一次
- 放行门禁：只有 `E` 结论「通」才往下一段派（`E` 降级 / 不通 → 如实报并停，用户明确要求继续除外）；`E` 给 `local_bind` 时交给 `adbd connect --target <地址>`；`L` 需要设备链路时同样先走 `E → D` 再转 `L`
- 红线：`E` 不通 / 降级不许派 `D` / `I` / `M`（用户明确要求继续除外）；`D` 不通不许派 `I`；需设备链路的 `L` 同理；`M` 唤醒只走一次；没确认通不说通

## 技术栈 / 目录
- 技术栈：Markdown、Agent Skills
- 关键目录：SKILL.md

## 构建与运行
```bash
# 安装依赖
把 SKILL.md 放到用户 skill 根 .user_skills/eglink/SKILL.md

# 构建
无构建步骤（纯 Markdown 单文件 skill）
```