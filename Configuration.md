# 配置体系 / Configuration

## 查找链（优先级从高到低）

1. **命令行参数 / 环境变量**（`agmind_*` 前缀，如 `agmind_API_KEY`、`agmind_BASE_URL`、`agmind_MODEL`）
2. **工作区 `config.json`**（按字段覆盖用户级）
3. **用户级 `~/.agmind/config.json`**（`--init` 写入；跨项目共享）
4. 旧目录回退（只读）：`~/.mini-agent/config.json`、`~/.miniagent/config.json`、`.agent/config.json`

`--config <路径>` 显式指定时只读该文件、不叠加——所见即所得。

**按字段合并不是整份替换**：项目里只写 `model` 也能继承用户级的 base_url / api_key。

## 最小示例

```json
{
  "provider": "teleai",
  "providers": [
    { "id": "teleai", "model": "your-model" }
  ],
  "api_key": "（可留空，走环境变量 agmind_API_KEY / TELEAI_API_KEY）"
}
```

## 多厂商配置（providers 数组）

```json
{
  "providers": [
    { "id": "teleai", "model": "model-a" },
    { "id": "deepseek", "model": "deepseek-chat" },
    {
      "id": "self-hosted",
      "base_url": "http://localhost:8000/v1",
      "api_key": "sk-...",
      "model": "qwen3-32b",
      "compatibility": "openai"
    }
  ],
  "provider": "deepseek"
}
```

- 预设只是兑底：同 id 条目可全量覆盖预设的 base_url / 模型
- `provider` 字段选择当前生效的条目（`--provider` / `/provider` 可切）
- 条目可声明 `compatibility`（openai / anthropic），切换厂商自动换协议

## 主备模型 fallbacks

```json
{
  "fallbacks": [
    "另一个模型名",
    { "provider": "deepseek", "model": "deepseek-chat" },
    { "base_url": "http://localhost:8000/v1", "api_key": "k", "model": "m" }
  ]
}
```

每个请求从主模型起试，重试耗尽仍失败（429 / 5xx / 402 / 404 / 网络不通）自动按序切备用（各有独立重试预算）；**401 / 403 / 400 不降级**（key 错了换模型没用）。厂商块内可声明块级优先。

## 三模型分工

| 字段 | 角色 | 说明 |
| --- | --- | --- |
| `model`（主模型） | 对话与工具调用 | 一切任务的主力 |
| `summary_model` | 上下文压缩摘要 | 写法同 fallbacks 条目；失败自动退回规则摘要。便宜模型省 token |
| `review_model` | 审查子代理 | review 子代理独立客户端；不可用自动回落主模型，审查步骤不缺席 |

usage 缓存命中统计进 `/cost`；`/model status` 一屏看全部分工与连通性。

## 项目级权限规则

`.agmind/settings.json`：

```json
{
  "permissions": {
    "allow": [
      "run_shell *pytest*",
      "write_file src/**"
    ],
    "deny": [
      "run_shell *rm -rf*"
    ]
  }
}
```

allow 规则匹配的工具调用免确认（高风险命令模式表仍然逐次确认）；deny 硬拒。

## 模型清单缓存

`--list-models` / `/model list` 的结果落盘 `~/.agmind/models-cache.json`（24h 新鲜期、条目上限 20）；`--refresh` / `/model list --refresh` 强拉；网络失败退回旧缓存并标注，无缓存退预设建议且标注「未经端点验证」。
