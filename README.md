# eglink
> EG Link 连接调度 skill：只做调度——easytier-mesh 是前提，先走它连上，再派 adbd / mmcp / eginstall

## 功能
- 前提：所有设备连接先走 easytier-mesh（`E`）走通，再派 adbd（`D`）/ eginstall（`I`）/ mmcp（`M`）
- 派活：局域网 / 内网 / 组网 → easytier-mesh；ADB / 无线调试 → easytier-mesh → adbd；装 APK / 设备部署 → easytier-mesh → adbd → eginstall；MT 管理器 MCP → easytier-mesh → mmcp
- 红线：`E` 不通不许派 `D` / `I` / `M`；`D` 不通不许派 `I`；没确认通不说通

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