# Agmind

**Agent mind for your codebase.** /ˈæɡmaɪnd/ · **ag**(ent) + **mind**（心智、推理）

> Agmind 是 **MiniAgent 的更名后续**（v0.8.0 起全量更名，五位一体：pip 包 / GitHub 仓库 / 模块 / 命令 / 数据目录全部为 `agmind`）。
> 一个零第三方依赖的命令行 AI 编程智能体——理解你的仓库、推理代码问题、施加精确修改。

## 快速上手

```bash
pip install agmind          # 或 uv tool install agmind
agmind --init               # 交互式配置：选厂商 → 填 Key → 拉模型清单
agmind                      # 任意目录启动
```

## 本 Wiki 导航

| 页面 | 内容 |
| --- | --- |
| [Home](Home) | 本页：项目简介与导航 |
| [Getting-Started](Getting-Started) | 安装、首次配置、厂商预设、常用启动姿势 |
| [Commands](Commands) | 斜杠命令全表（/help /model /provider /mcp /skills …）与 CLI 参数 |
| [Architecture](Architecture) | Agent Loop / 工具层 ACI / 上下文压缩 / 权限沙箱 / 会话检查点 |
| [Configuration](Configuration) | 配置体系：查找链、providers 多厂商、fallbacks、summary/review 模型分工 |
| [Ecosystem](Ecosystem) | MCP / Skills / Hooks / Plugins / 三级记忆与子代理 |
| [FAQ](FAQ) | 常见问题（含 PyPI 包名历史：codemist / miniagent 澄清） |
| [Changelog-History](Changelog-History) | 版本史要点与命名战史（三轮撞名、全量改名） |

## 核心特性一览

- **零依赖**：Python 3.10+ 标准库实现，clone 下来就能跑；任意 OpenAI 兼容端点（天翼 MaaS / DeepSeek / Qwen / Ollama / vLLM / Anthropic）
- **自绘终端 TUI**：无 prompt_toolkit / rich / readline——带边框输入框、CJK 软折行、Tab 补全菜单、流式 Markdown、思考链直显、固定底部状态栏
- **Agent 内核**：工具树形合并、上下文压缩（辅助模型摘要）、权限沙箱（项目级规则）、会话检查点与 /rewind、hooks 门禁、子代理（explore / review / research）
- **质量基建**：475 离线测试用例全绿、32 题评测集、轨迹归档回放、CI 双分支绿

## 链接

- 仓库：https://github.com/Sogrey/agmind
- PyPI：https://pypi.org/project/agmind（`pip install agmind`）
- 问题反馈：https://github.com/Sogrey/agmind/issues

> 注：PyPI 上的 `codemist` 是本项目 v0.7.0 的历史发行名（保留不再更新）；PyPI 上的 `miniagent` 是他人的 Flask 框架，与本项目无关联。
