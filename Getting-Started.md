# 快速上手 / Getting Started

## 安装

```bash
# pip（任一方式）
pip install agmind

# uv（推荐，隔离环境安装工具）
uv tool install agmind

# 国内网络可换清华镜像
pip install agmind -i https://pypi.tuna.tsinghua.edu.cn/simple
```

装好后命令是 `agmind`；也可以从源码直接 `python -m agmind` 运行。

> 开发版（跟踪 main 分支）：`pip install git+https://github.com/Sogrey/agmind`（非发布提交，不推荐日常使用）。

要求 Python 3.10+，零第三方依赖。

## 首次配置（三选一）

```bash
agmind --init   # 交互向导：↑↓ 单选厂商（天翼AI/DeepSeek/…/自定义）→ 填 Key
                # （明文回显、401 鉴权失败自动要求重输）→ 验证并列出该 Key 下可用模型
                # → ↑↓ 单选默认模型；写入用户级 ~/.agmind/config.json，之后任意目录可用
```

- **环境变量**：`agmind_API_KEY` / `OPENAI_API_KEY`（或厂商专属变量如 `TELEAI_API_KEY`），优先级最高
- **项目配置**：`cp config.example.json config.json`，在 `providers` 块内填 api_key（config.json 已被 git 忽略）
- **配置查找链**：环境变量 > 工作区 `config.json` > 用户级 `~/.agmind/config.json` > 旧目录回退（`~/.mini-agent/`、`~/.miniagent/`，v0.8.0 改名前的位置，只读兼容）

## 厂商预设（内置 11 家）

| 预设 id | 厂商 | 端点 |
| --- | --- | --- |
| teleai | 天翼 AI | https://ark.cn.teleaihack.com/v3 |
| deepseek | DeepSeek | https://api.deepseek.com/v1 |
| anthropic | Anthropic（Claude，官方） | https://api.anthropic.com/v1 |
| dashscope | 阿里百炼 | https://dashscope.aliyuncs.com/compatible-mode/v1 |
| zhipu | 智谱 | https://open.bigmodel.cn/api/paas/v4 |
| moonshot | Kimi | https://api.moonshot.cn/v1 |
| siliconflow | 硅基流动 | https://api.siliconflow.cn/v1 |
| volcengine | 火山方舟 | https://ark.cn-beijing.volces.com/api/v3 |
| openai | OpenAI | https://api.openai.com/v1 |
| ollama | Ollama（本地） | http://localhost:11434/v1 |
| custom | 自定义 | 自填 |

双协议：`openai`（Chat Completions + Bearer，默认）与 `anthropic`（Messages API + x-api-key）；`--compatibility` 或厂商块 `compatibility` 字段声明，`/provider` 切换自动换协议。

## 常用启动姿势

```bash
agmind                          # 当前目录为工作区启动 REPL
agmind -C <工作区路径>           # 指定工作区
agmind -p "任务描述"             # 单次任务模式（非交互）
agmind --list-models            # 列出当前 Key 下可用模型（24h 缓存）
agmind --list-models --refresh  # 强制刷新
agmind --resume                 # 恢复最近会话
agmind --resume <会话ID>         # 恢复指定会话
agmind --provider deepseek -m deepseek-chat   # 临时切厂商/模型（本进程）
agmind --yes                    # 自动批准低风险工具调用（高风险仍逐次确认）
```

## 工作区约定（git 忽略）

- `.agmind/tmp/` — agent 中间产物
- `.agmind/skills/` — 工作区技能（项目级，团队可共享）
- `.agmind/commands/` — 自定义斜杠命令（Markdown 文件）
- `.agmind/settings.json` — 项目级权限规则（permissions.allow/deny）
- `config.json` — 工作区配置
- 用户级（跨项目）：`~/.agmind/`（config.json / skills / models-cache.json）
