# 常见问题 / FAQ

## pip 包名与命令名？

`pip install agmind` → 命令就是 `agmind`。v0.8.0 起五位一体统一（发行名/仓库/模块/命令/数据目录）。

## PyPI 上的 codemist 和 miniagent 是什么？

- **codemist**：本项目 v0.7.0 的历史发行名（2026-12-17 当天上午以它首发上架），下午全量改名 agmind 后保留作历史发行，不再更新。要装就用 `agmind`。
- **miniagent**：他人的 Flask 服务框架（2023 年项目），与本项目**从始至终无关联**——这也是当初不能直接注册 miniagent 系名字的原因。

## 数据目录在哪？旧数据怎么办？

- v0.8.0 起：`~/.agmind/`（config.json / skills / models-cache.json）
- 旧 `~/.mini-agent/`、`~/.miniagent/` 自动只读回退，不迁也能用；想迁：

```powershell
Rename-Item ~\.mini-agent .agmind
```

## 支持哪些模型厂商？

11 家内置预设（teleai / deepseek / anthropic / dashscope / zhipu / moonshot / siliconflow / volcengine / openai / ollama / custom），任意 OpenAI 兼容端点（含 vLLM 自建）+ Anthropic Messages 协议。见 [Getting-Started](Getting-Started)。

## 密钥必须写进文件吗？

不用。环境变量优先级最高：`agmind_API_KEY` / `OPENAI_API_KEY` / 厂商专属（`TELEAI_API_KEY` 等）。`--init` 向导里 Key 留空即走环境变量（值不落盘）。

## 怎么自动批准工具调用（少点确认）？

- 启动 `--yes`：自动批准低风险
- `/auto`：会话内开关
- 项目级白名单：`.agmind/settings.json` 的 `permissions.allow`
- **高风险命令（rm 类、格式化类等）始终逐次确认**，无法关闭

## 怎么打断跑偏的任务？

Ctrl-C 一键打断当前轮次（消息回滚到轮前），`/retry` 重跑；改坏了文件用 `/undo`（最近一次写操作）或 `/rewind`（整轮对话连文件回滚）。

## 上下文快满了怎么办？

自动压缩（超阈值触发，可配 summary_model 用便宜模型做摘要）；`/compact` 手动立即压缩；`/cost` 查看当前 token 用量。

## 遇到 bug / 有功能建议？

https://github.com/Sogrey/agmind/issues —— 附上版本号（`agmind --version`）与复现步骤。开发状态见仓库 [DEV-STATUS.md](https://github.com/Sogrey/agmind/blob/main/DEV-STATUS.md)。
