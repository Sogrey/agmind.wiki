# 版本史要点 / Changelog History

> 完整更新日志见仓库 README（[中文](https://github.com/Sogrey/agmind/blob/main/README.md#更新日志) / [English](https://github.com/Sogrey/agmind/blob/main/README.en.md#changelog)）。

## 里程碑速览

| 版本 | 日期 | 一句话 |
| --- | --- | --- |
| v0.1.0 | 2026-12-11 | 初始内核：Loop / 8 工具 / 权限沙箱 / 压缩 / 检查点 |
| v0.2.x | 2026-12-11 | 自绘 TUI 全套 + 键位语义 + 配置体系 + 跨对话长期记忆 |
| v0.3.x | 2026-12-11/12 | Hooks / 文件命令 / /sessions /fork / WebFetch / 写后快检 / /rewind |
| v0.4.x | 2026-12-12 | 编排能力四项：Subagents / 默认钩子验证回路 / verifier 交叉审查 / Skills 渐进披露 / 项目级权限 |
| v0.5.x | 2026-12-12 | MCP（stdio + StreamableHTTP + 资源与提示词）+ Plugins + 评测扩容 30 题 |
| v0.6.0 | 2026-12-12 | 验证回路补完：类型检查钩子 + auto-review 门禁；雷达 9.0 |
| v0.6.1–0.6.9 | 2026-12-13 | 打包 A 阶段 + 厂商配置（预设/向导/fallbacks/摘要分工）+ 离线回归 + 记忆防膨胀 + 发版半自动脚本 |
| v0.6.10/11 | 12-14/15 | CI pyc 同秒陷阱修复；web_fetch 健壮性（cf 挑战/mtime 续传/SSRF 闭环） |
| v0.6.12–15 | 2026-12-16/17 | WebSearch 三引擎 + research 子代理 + 固定状态栏；厂商 A/B 批（/model status、清单缓存、review_model、anthropic 协议层）；状态栏真机坑四连修 |
| v0.7.0 | 2026-12-17 | 发行基建：以 codemist 之名首发上架 PyPI；发版流水线五坑磨合成型 |
| v0.8.0 | 2026-12-17 | **全量改名 agmind**：五位一体统一；55 文件替换；470 测试绿 |
| v0.8.1 | 2026-12-17 | 品牌定稿：官方文案、Slogan、PyPI 页面换装、安装段切正式渠道 |

## 命名战史（为什么叫 agmind）

**PyPI 实际拦截规则**：候选名去掉 `-_.` 分隔符（norm 归一化）后与任何现有项目等价即拒；`/pypi/X/json` 404 ≠ 可注册（带杠/下划线变体存在时 API 查重必漏）。可靠预检 = 候选名全部分隔符变体的 simple URL 均 404。

| 候选 | 结果 |
| --- | --- |
| miniagent / mini-agent / miniagent-cli | ❌ 撞 2023 年 Flask 包及其 norm 等价 |
| agentlite | ❌ 撞 agent-lite |
| minicode | ❌ 被他人占用（2025 年加密工具，Lv Wenlong） |
| nanocode | ❌ 撞 nano-code / nano_code |
| **agmind** | ✅ 全变体 404，零碰撞（agent + mind，智能体的心智） |

## 发版流水线五坑（release.yml 成型记）

1. publish action 会把 dist 里所有文件当 Python 包校验——SHA256SUMS.txt 须移出产物目录
2. TestPyPI 装包验证必须用 `/simple/` 索引端点（`/legacy/` 是上传端点，404）
3. uvx 在发行名≠命令名时必须 `--from <包名> <命令>`（v0.8.0 起两者同名，写法仍保留）
4. pypi job 必须显式 `needs: [build, testpypi]`，否则 GitHub Actions 连带 skip
5. TestPyPI 文件不可删，重跑同版上传须 `skip-existing: true`
