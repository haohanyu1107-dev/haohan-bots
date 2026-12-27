# haohan-bots

两个 Telegram 订阅管理机器人的**入口仓库**。源码、文档、Issue 与提交历史已拆分为两个独立仓库：

| 项目 | 运行时 | Bot | 仓库 |
|---|---|---|---|
| **subs-bot** | Python 3.13 · python-telegram-bot · SQLite · aiohttp | [@haohan_chatBot](https://t.me/haohan_chatBot) | **[haohanyu1107-dev/subs-bot](https://github.com/haohanyu1107-dev/subs-bot)** |
| **substore-bot** | Node 20+ 单文件 `bot.mjs` · JSON 存储 | [@haohan_subbot](https://t.me/haohan_subbot) | **[haohanyu1107-dev/substore-bot](https://github.com/haohanyu1107-dev/substore-bot)** |

## 两者共同的订阅能力

- 📥 订阅收录 / 流量与到期解析 / 回收站 / 自动刷新
- 🔗 多客户端格式转换（Clash / sing-box / Surge / Quantumult X / Loon / v2rayN …）
- 🌐 订阅链接 / 聚合 / 单节点合集 / 短链 / 二维码 / 入口出口探针
- 🧩 单节点合集面板：国家分布、节点清单、选格式页、延迟测试·清理、刷新去重、整小订阅
- 🛡 去广告、🚦 分流规则（AI / Telegram / 国内直连 / 媒体 / 私有网段）
- 🧪 **AI API 识别**：`/ai` 或直接发 API 地址 + Key → 探测 `/models` → Rich 表格（接口可用性 + 模型清单）

## 部署

各自仓库的 `README.md` 写有完整的部署步骤；当前生产实例运行在甲骨文东京 ARM 节点，systemd 单元 `subs-bot`（:8787）与 `substore-bot`（:8790）。

> 本仓库仅保留入口说明；早先的合并快照（`subs-bot/`、`substore-bot/` 目录及同名分支）已移除，完整历史见上述两个仓库。
