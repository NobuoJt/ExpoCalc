# AGENTS.md

AI エージェントがこのリポジトリを触るときの要点。全体規約は server-nobuo の `PROJECT-RULES.md`（§4 Git / §8 Definition of Done / §11 Web フロントエンド）。

## このリポジトリについて

- カメラの露光計算機。React + TypeScript + Vite の静的 SPA。
- 公開は Cloudflare Pages（`https://expocalc.nobuo.pgw.jp/`）。サーバー上の unit は無い。
- Service Worker は持たない（追加しない）。
- ドキュメント入口は `docs/README.md`。

## コマンド

```sh
pnpm install
pnpm dev
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm licenses   # OSS 一覧を src/generated/licenses.json に生成
```

- 検証は `pnpm lint` → `pnpm typecheck` → `pnpm test` → `pnpm build` の順で通す。
- `npm` / `yarn` を使わない。ロックファイルは `pnpm-lock.yaml` のみ。

## 構成

| パス | 役割 |
|---|---|
| `src/` | UI と露出計算のロジック |
| `test/` | `node --test` のテスト |
| `public/` | 静的ファイル |
| `.github/workflows/ci-cd.yml` | lint / typecheck / build / test |

## UI の決まり（§11）

- 設定とヘルプへの導線を必ず置く。ヘルプに本体バージョン、著作権、ライセンス、OSS 一覧を出す。
- テーマはマテリアルデザイン / デジタル庁 / smartHR とダーク対応。色は CSS 変数に集約する。
- Service Worker を持たないため、SW バージョンは「なし」と明記する。

## 変更後

- コード・UI・設定を変えたら `package.json` の patch を +1 する。
- `README.md` と `docs/README.md` を同じコミットで更新する。
- コミットは Conventional Commits。要約は日本語でよい。push は指示があるまでしない。
