# onebox-collector

Archive text, images, Douyin shares, and WeChat Official Account articles received through WeChat Customer Service into one Markdown file per day. Media files live alongside each note in `assets/`. The archive can optionally sync to Nutstore via WebDAV.

[中文速览](#中文速览)

## Run locally

Requires Go 1.25 or later. Before starting the collector, export the four required WeCom variables listed in the [example environment file](.env.example).

```sh
go test ./...
go run ./cmd/collector
```

By default, the collector receives callbacks at `/webhook/kf` on `:8080`. The internal listener at `127.0.0.1:8081` serves `/healthz` and `/metrics`. Setting `ADMIN_TOKEN` enables message replay at `POST /admin/replay/{msg_id}`.

Notes are written to `./collect/YYYY-MM-DD/YYYY-MM-DD.md` using the message date in Asia/Shanghai. SQLite state and daily backups are stored in `./data/`.

For public deployment, credentials, and end-to-end verification, see the [deployment checklist](docs/部署与联调清单.md). For archive paths and file conventions, see the [Vault file contract](spec/SPEC.md). Both guides are in Chinese.

## Processing behavior

- After validating a callback, the collector saves the notification to SQLite and fetches messages in the background, one page at a time for each customer service account. It commits each page's messages and cursor together before fetching the next page.
- The collector deduplicates repeated deliveries with the same channel and message ID. Sending the same content again from WeChat produces a new message ID and a separate entry. Identical media on the same day share an asset file.
- Douyin videos are archived when available. If a share cannot be resolved, the collector keeps the original link and records the reason. If metadata is available but the download temporarily fails, it retries after delays of 1, 5, and 30 minutes. If all retries fail, it keeps the metadata and link.
- WeChat Official Account shares retain the card metadata, original link, and cover image when available. Set `OFFICIAL_FETCH=true` to fetch the article body.
- WebDAV sync has its own retries. The collector merges recognizable entries from conflict copies into the main note in chronological order. If it cannot reliably merge an edit, it keeps the conflict copy and logs a warning.

## 中文速览

将微信客服收到的文字、图片、抖音分享和公众号文章按天归档为 Markdown。媒体保存在笔记同级的 `assets/` 目录，可通过 WebDAV 同步到坚果云。

本地运行需要 Go 1.25 或更新版本。启动前按 [配置样例](.env.example) 设置企微环境变量。公网部署、凭证和验收步骤见 [部署与联调清单](docs/部署与联调清单.md)，归档目录和文件规则见 [Vault 文件契约](spec/SPEC.md)。
