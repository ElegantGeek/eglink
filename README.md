# eglink
> EG Link 连接调度 skill：只做调度，把连接类请求派给 easytier-mesh / adbd / mmcp 三个独立 skill

## 功能
- 派活：局域网 / 内网 / 组网 → easytier-mesh；ADB / 无线调试 → adbd；MT 管理器 MCP → mmcp
- 流程：定去向 → 转交 → 换人（链路 / 网络不通交 easytier-mesh）→ 回报 → 状态总览
- 红线：没确认通不说通；用户点名了哪个 skill 就直接用那个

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
