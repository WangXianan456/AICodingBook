# 附录 B 常用命令与操作速查

## 说明

本附录用于快速回顾常见命令与高频操作入口。由于工具会持续更新，命令细节应以官方文档为准。

## 一、Claude Code 常用命令（Commands）

以下命令基于本书校对时可见的 Anthropic 官方资料（截至 `2026-04-01`）：

| 命令 | 用途 |
| --- | --- |
| `/help` | 查看帮助与可用命令 |
| `/clear` | 清空当前会话历史 |
| `/compact [instructions]` | 压缩上下文，可附带压缩重点 |
| `/config` | 查看或修改配置 |
| `/doctor` | 检查安装与运行环境状态 |
| `/memory` | 编辑或查看 `CLAUDE.md` 记忆文件 |
| `/mcp` | 管理 MCP 连接和认证 |
| `/review` | 请求代码审查 |
| `/agents` | 管理和使用自定义子代理 |
| `/permissions` | 查看或调整权限设置 |
| `/status` | 查看账号和系统状态 |
| `/model` | 切换或选择模型 |
| `/add-dir` | 添加额外工作目录 |
| `/terminal-setup` | 安装终端换行绑定 |

## 二、Claude Code 常用交互快捷方式

| 操作 | 说明 |
| --- | --- |
| `Ctrl+C` | 取消当前输入或生成 |
| `Ctrl+D` | 退出当前会话 |
| `Ctrl+L` | 清屏但保留会话历史 |
| `Esc` + `Esc` | 编辑上一条消息 |
| `Shift+Tab` | 切换权限模式 |
| `\` + `Enter` | 多行输入 |
| `Ctrl+J` | 插入换行 |

## 三、Claude Code 常用管理命令

以下内容基于本书校对时可见的官方资料页面示例（截至 `2026-04-01`）：

| 命令 | 用途 |
| --- | --- |
| `claude mcp list` | 查看 MCP 服务列表 |
| `claude mcp get <server>` | 查看指定 MCP 服务配置 |
| `claude mcp remove <server>` | 删除 MCP 服务配置 |
| `claude mcp serve` | 将 Claude Code 作为 MCP 服务器提供能力 |

## 四、Claude Code 配置文件位置速查

| 位置 | 用途 |
| --- | --- |
| `~/.claude/settings.json` | 用户级配置 |
| `.claude/settings.json` | 项目级共享配置 |
| `.claude/settings.local.json` | 项目级本地配置，不建议提交 |
| `./CLAUDE.md` | 项目记忆 |
| `~/.claude/CLAUDE.md` | 用户记忆 |
| `.claude/agents/` | 项目级子代理 |
| `~/.claude/agents/` | 用户级子代理 |
| `.claude/commands/` | 项目级自定义命令 |
| `~/.claude/commands/` | 用户级自定义命令 |

## 五、Codex 高常用操作入口速查

按本书校对时可见的 Codex 官方资料（截至 `2026-04-01`），Codex 覆盖 App、IDE Extension、CLI、Web、Integrations、Automation 等多个入口。对读者来说，更实用的速查方式是按“操作入口”记忆：

| 操作入口 | 适用场景 |
| --- | --- |
| App | 日常交互、任务委托、对话式推进 |
| IDE Extension | 在编辑器中联动开发 |
| CLI | 在命令行工作流中协作 |
| Web | 远程查看、轻量任务、异步处理 |
| Integrations | 对接外部系统或平台 |
| Automation | 自动化与后台工作流 |

## 六、日常高频操作建议

### 代码阅读

1. 先让工具总结目录结构。
2. 再让工具识别入口文件和主调用链。
3. 最后再要求解释某个具体函数或模块。

### Bug 排查

1. 先提供现象、日志和已排除项。
2. 再要求工具列出候选原因和排查顺序。
3. 最后才进入修复建议和验证建议。

### 新功能开发

1. 先拆需求。
2. 再梳理影响模块。
3. 再生成最小实现方案。
4. 最后补测试与验证清单。

### 文档与脚本

1. 明确输入来源。
2. 指定输出结构。
3. 明确受众或运行环境。
4. 补必要验证。

## 七、使用提醒

1. 命令和配置项属于版本敏感信息，使用前优先查看官方文档。
2. 真正决定质量的不是命令多少，而是任务目标、上下文和验证是否清楚。
3. 对高风险操作，应优先控制权限和执行边界。
