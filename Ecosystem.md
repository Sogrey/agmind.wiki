# 生态 / Ecosystem

## MCP（Model Context Protocol）

`.agmind/settings.json` 配置 MCP 服务器：

```json
{
  "mcp_servers": {
    "search": {
      "command": "path/to/server",
      "args": ["--opt"]
    },
    "remote": {
      "url": "https://example.com/mcp",
      "headers": { "Authorization": "Bearer xxx" }
    }
  }
}
```

- 传输：stdio 与 StreamableHTTP（SSE 解析、会话回带、鉴权头透传）双支持；`mcpServers` 驼峰写法兼容
- 服务器的工具动态注册进工具表（调用前逐次确认）；prompts 并入 skill_read 统一入口，resources 变零参只读工具
- `/mcp` 列服务器，`/mcp <服务器> [任务]` 指定执行；首次接入可用 `/skill mcp-setup` 引导
- 子代理不接 MCP 生态面（上下文保护）

## Skills（渐进披露）

- **内置兑底**：find-skills（skills.sh 检索与引入引导）、skill-creator（技能创建引导）、mcp-setup（MCP 接入引导）
- **用户级**：`~/.agmind/skills/<名字>/SKILL.md`（跨项目）
- **工作区**：`.agmind/skills/<名字>/SKILL.md`（项目级，团队共享，可覆盖同名）
- **插件**：插件目录提供

SKILL.md 是带 frontmatter 的 Markdown（`name` + 单行 `description`）；系统提示只注入索引，正文按需 `skill_read` 加载——不打爆上下文。`/skills` 查看全部（标注来源），`/skill <名> <任务>` 直接用（Tab 补全）。

## Hooks（生命周期钩子）

`.agmind/settings.json`（或用户级）：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "edit_file|write_file",
        "command": "ruff check --quiet \"$AGMIND_FILE\" 1>&2"
      }
    ]
  }
}
```

- 5 事件：PreToolUse / PostToolUse / Stop / SessionStart / SessionEnd
- 退出码语义：2 = 拦截/门禁（PostToolUse 诊断回灌给模型，Stop 拦一次要求继续）；1 = 警告不拦；0 = 放行
- 零开销铁律：无配置零进程；类型检查默认钩子只在探测到 mypy/pyright **配置文件**且工具可用时才注入
- stdout→stderr 重定向关键（否则拦而不报）

## Plugins（插件）

manifest + 五积木聚合，`--plugin <目录>` 加载（可重复；工作区 `.agmind/plugins/` 自动扫描）：

- commands（斜杠命令）/ skills / hooks / mcp（服务器）/ permissions（项目规则）

## 三级记忆

| 层 | 存储 | 说明 |
| --- | --- | --- |
| 工作记忆 | 当前对话 messages | 每轮压缩检查 |
| 长期记忆 | `~/.agmind/memory/MEMORY.md` + `.agmind/memory/` | 模型用 memory_append 记关键决策/踩坑/用户偏好；新会话自动注入；100 条滚动淘汰 |
| 每日日志 | `.agmind/memory/sessions/` | 会话摘要滚动摘录；30 天清理；/memory forget / dedupe 管理 |

内置防膨胀：归一化去重、访问频率统计衰减。

## 子代理

`task` 工具派发（白名单只读、禁 shell/网络/套娃）：

- `agent_type=explore`：多文件调研，只回摘要
- `agent_type=review`：审查本会话改动（改动清单自动注入），APPROVE / REQUEST_CHANGES
- `agent_type=research`：联网调研（web_search 独立预算，防注入提示词）
