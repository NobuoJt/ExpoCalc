# ExpoCalc — docs

このリポジトリのドキュメント入口。機能・計算式・設定の詳細は `../README.md` を正とする。

## 役割

- カメラの露光計算機。React + TypeScript + Vite の静的 SPA。
- 公開: `https://expocalc.nobuo.pgw.jp/`（Cloudflare Pages `expocalc.pages.dev`）。
- 本体バージョン: `../package.json` の `version`（2026-12-03 時点 `1.0.5`）。

## 開発

```sh
pnpm install
pnpm dev
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

- Node 24 / pnpm。`npm` / `yarn` を使わない。
- CI: `.github/workflows/ci-cd.yml` が lint → typecheck → build → test を実行する。
- 配信は Cloudflare Pages。CI 自体はデプロイを行わない。

## 構成

| パス | 内容 |
|---|---|
| `src/` | UI と露出計算のロジック |
| `test/` | `node --test` のユニットテスト |
| `public/` | 静的ファイル |
| `../README.md` | 機能、計算モード、設定オプション、計算式 |

## 運用

- サーバー上の unit は無い。公開・TLS・DNS は Cloudflare Pages と `~/server-build/docs/SERVICE.md` を正とする。
- ロールバックは Cloudflare Pages のデプロイ履歴、または `git revert` で行う。
- 秘密情報は持たない。`.env` を追加しない。

## 既知の制約

- 詳細な設計書・運用手順はまだ無い。必要になったら `architecture.md` / `operations.md` / `completion-log.md` を追加する。
- Service Worker は使っていない。追加する場合は `~/server-build/docs/PROJECT-RULES.md` §11.4 に従う。

## 参照

- `../README.md`
- `../AGENTS.md` は無い。全体規約は `~/server-build/docs/PROJECT-RULES.md`
- `~/server-build/docs/SERVICE.md`（公開 URL・Pages）
