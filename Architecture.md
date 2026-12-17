# 架构 / Architecture

> 本文是设计导览；执行流程细节见仓库 docs/architecture.md。

## 一次 run() 的生命周期

```
用户输入 → [压缩检查] → 模型流式输出 → 有工具调用则（解析→审批→钩子→执行→回灌）→ 循环
→ 模型不再调用工具 → 返回最终答复
```

所有副作用经过 Policy（权限）；所有消息落到 Session（JSONL 事件日志）；所有工具结果做截断。

## 分层

```
cli.py        命令行与 REPL、斜杠命令分发、--init 向导、/provider 交互切换
loop.py       Agent Loop、系统提示词、审批、钩子接入、Stop 门禁、中断续跑 ← 编排心脏
tools.py      14 个工具 + JSON Schema + 按配置门控
llm.py        双协议模型客户端（OpenAI / Anthropic，SSE / tool_calls / 主备 fallbacks）
context.py    token 估算、截断、压缩（辅助模型摘要底稿）、协议清理
policy.py     权限决策、路径沙箱、项目级规则、危险命令分级
session.py    JSONL 事件日志、快照、检查点、列表/fork
tui.py        banner、工具树形合并、思考直显、执行期转圈、固定底部状态栏
editor.py     输入框（边框、原始键事件、补全、历史、软折行）
subagent.py   子代理（explore/review/research 三角色、白名单工具、审查模型分工）
hooks.py      生命周期钩子（5 事件、退出码语义、零开销）
mcp.py        MCP 客户端（stdio + StreamableHTTP、动态注册、生命周期）
providers.py  厂商预设、多厂商配置合并、模型清单缓存
skills.py     技能渐进披露（内置兑底 + 用户级 + 工作区索引）
plugins.py    插件（manifest + 五积木聚合）
memory.py     跨对话长期记忆（MEMORY.md + 每日日志 + 归并遗忘）
```

## 关键设计

### Agent Loop 与 Stop 门禁
模型不再调用工具不代表完成——Stop 钩子（如 auto-review）可以拦一次要求继续处理（拦一次防死循环）；未过审查门禁的大改动会被提示先派 review 子代理。

### 工具层（ACI）
14 个内置工具：read_file / write_file / edit_file / list_files / grep / run_shell / web_fetch / todo_write / todo_read / memory_read / memory_append / skill_read / task / find-skills 生态。只读类批量出现时并行执行（线程池），写/命令类串行；前置检查与结果回灌保持原顺序。

### 子代理三角色（只读、上下文保护阀）
- **explore**：读文件、只回摘要——多文件归纳任务派它，避免主上下文被整仓读入
- **review**：审查子代理，自动拿到本会话改动清单，返回 APPROVE / REQUEST_CHANGES
- **research**：联网调研（独立轮数预算、防注入提示词）

### 上下文压缩
token 超阈值时压缩：优先 summary_model（便宜模型做摘要，失败退规则摘要），消息裁剪保留关键轮次。

### 权限沙箱
- 工具级：Policy 分级（hard_deny / requires_approval / 放行；run_shell 有高危命令模式表）
- 路径级：写入限工作区内；危险路径（密钥文件等）硬拒
- 项目级：`.agmind/settings.json` 的 permissions.allow/deny 规则

### 固定底部状态栏
DECSTBM ANSI 滚动区把最后一行划给状态栏（模式提示 + 工作区路径），对话输出都在滚动区内滚动；带几何哨兵（终端缩放/拖拽后 200ms 内自动重布）与光标救援。

## 自托管口径

零第三方依赖是不变宪法——运行只需 Python 3.10+ 标准库；开发建议有 ruff（lint）、可选 mypy（类型检查钩子）。
