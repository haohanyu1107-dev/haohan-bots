# haohan-bots

两个 Telegram 订阅管理 bot 的甲骨文生产部署快照（2026-12-27，`140.245.93.164`）。

| 目录 | 运行时 | systemd 单元 | 端口 | Bot |
|---|---|---|---|---|
| `subs-bot/` | Python 3.13 + python-telegram-bot | `subs-bot` | 8787 | @haohan_chatBot |
| `substore-bot/` | Node 22 单文件 `bot.mjs` | `substore-bot` | 8790 | @haohan_subbot |

- 密钥与运行数据不入库：`.env`、`data/`、`raw/`、`bot-data.json`、`.venv/`、`node_modules/` 均在各目录 `.gitignore` 内。
- 部署：备份 → 覆盖文件 → `systemctl restart <unit>` → 核对 `/health` 与 journal。
- 分支：
  - `main`：两目录合并快照。
  - `subs-bot`：subs-bot 仓库 `main` 完整历史（tip `4751e17`）。
  - `substore-bot`：substore-bot 仓库 `master` 完整历史（tip `3960d11`）。
