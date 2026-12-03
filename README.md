# ExpoCalc - Camera Exposure Calculator

> 詳細・運用メモ: [docs/README.md](docs/README.md)

ExpoCalcは、カメラの露出に関するパラメータを計算するインタラクティブなWebアプリケーションです。React、TypeScript、Viteで構築されたモダンなカメラ露出計算機です。

![image](https://github.com/user-attachments/assets/a43c690e-9403-4121-8ed1-a3e2316fc764)

## 実装先

[動作ページ](https://expocalc.pages.dev/)

## 機能

- **EV (Exposure Value)**: 露出値と明るさの言語的表現
- **AV (Aperture Value)**: 絞り値 (f-stop)
- **TV (Time Value)**: シャッタースピード
- **ISO**: 感度

### 計算モード

1. **単一計算 (3入力 → 1出力)**: 3つのパラメータから1つの値をリアルタイム計算
2. **1次元表 (2入力 → 2出力)**: 2つの固定パラメータから等価露出の組み合わせ表を生成
3. **マトリックス表 (1固定 → 1出力)**: 1つの固定パラメータから2次元マトリックス表を生成

### 操作機能

- **リアルタイム計算**: パラメータ変更時の自動計算
- **ステップ調整**: +/- 1段、1/2段、1/3段のボタン操作
- **一般表現入力**: f/2.8、1/125、ISO400などの形式での入力対応
- **範囲警告**: 設定範囲外の値や一般的でない値の警告表示
- **レスポンシブデザイン**: モバイル・デスクトップ対応

### 設定オプション

- **段数設定**: 1段 (1 stop)、1/2段 (1/2 stop)、1/3段 (1/3 stop)
- **値の範囲**: 各パラメータの最小値・最大値を調整可能
- **詳細値表示**: 厳密表現値と統一表現値の切り替え
- **EV-明るさ目安表**: 折りたたみ可能な参考表
- **UIテーマ**: オリジナル / マテリアルデザイン / デジタル庁 / smartHR
- **カラーモード**: ライト / ダーク（初回は OS 設定に追従、選択は localStorage に保存）

### 表示・ヘルプ

- ヘッダーとフッターに「設定」「ヘルプ」への導線があります。
- ヘルプには本体バージョン、`Service Worker: なし`、著作権（© 2026 NobuoJt）、
  本体ライセンス（MIT License）、使用 OSS ライブラリの一覧（折りたたみ）を表示します。
- OSS 一覧は `pnpm licenses list --prod --json` から生成した `src/generated/licenses.json` を
  そのまま表示しています。更新は `pnpm run licenses` で行います。
- テーマは CSS 変数（`src/index.css`）で切り替え、選択時に `<meta name="theme-color">` と
  `color-scheme` を更新します。

### デフォルト範囲

- **EV**: -6 ～ 16 (星空 ～ 真夏のビーチ)
- **AV**: 0 ～ 10 (F1.0 ～ F32)
- **TV**: -3 ～ 13 (8秒 ～ 1/8000秒)
- **ISO**: 0 ～ 11 (ISO100 ～ ISO204800)

## 開発環境の構築

### 必要な環境

- Node.js (v22以上)
- pnpm (v10以上)

### インストール

```bash
pnpm install
```

### 開発サーバーの起動

```bash
pnpm dev
```

ブラウザで <http://localhost:5173/> にアクセス

### ビルド

```bash
pnpm build
```

静的ファイルが `dist/` フォルダに生成されます。

### ライセンス一覧の生成

```bash
pnpm run licenses
```

`pnpm licenses list --prod --json` の結果を `src/generated/licenses.json` に出力します。

### プレビュー

```bash
pnpm preview
```

ビルドされたファイルをローカルサーバーでプレビュー

## 技術スタック

- **React 19** - UIライブラリ
- **TypeScript** - 型安全性
- **Vite 7** - ビルドツール
- **CSS** - スタイリング（レスポンシブ対応、Flexbox/Grid）
- **カスタムファビコン** - 絞りマークのSVGアイコン

## プロジェクト情報

- **バージョン**: 1.0.5
- **作成日**: 2025年7月17日
- **作者**: NobuoJt
- **ライセンス**: MIT License

## GitHub Actions 設定

このリポジトリの GitHub Actions は CI 専用です（lint / build）。

Cloudflare Pages のデプロイは Cloudflare 側の Git 連携（`main` 監視）で実行します。

### Dependabot 自動マージに必要な設定

- リポジトリ設定で Auto-merge を有効化
- `main` ブランチ保護ルールで CI を必須に設定
- 必要に応じて「Pull request approvals」を 1 に設定

Dependabot の自動マージは、`semver-patch` と `semver-minor` の更新のみを対象にしています。

### Branch protection 推奨設定（`main`）

- Require a pull request before merging: ON
- Required approvals: 1
- Dismiss stale pull request approvals when new commits are pushed: ON
- Require status checks to pass before merging: ON
- Required status checks: `CI/CD / ci`
- Require branches to be up to date before merging: ON
- Require conversation resolution before merging: ON
- Include administrators: ON
- Allow force pushes: OFF
- Allow deletions: OFF

補足:

- Deploy は Cloudflare 側で実行するため、`Require deployments to succeed before merging` は OFF 推奨
- Dependabot 自動マージを使う場合は、Repository の Auto-merge 設定と、Actions による PR 承認許可を有効化

## 露出計算の基本

露出は以下の関係式で表されます：

```plane
EV = AV + TV - ISO
```

- **EV**: 露出値（明るさを表す）
- **AV**: 絞り値（f値の対数表現）
- **TV**: シャッタースピード値（シャッター時間の対数表現）
- **ISO**: ISO感度値（感度の対数表現）

### 明るさの目安

| 明るさの目安 | EV値 | 照度 |
| ----------- | --- | ---- |
| 真夏のビーチ | EV16 | 164kLux |
| 快晴 | EV15 | 81.9kLux |
| 晴れ | EV14 | 41.0kLux |
| 薄日 | EV13 | 20.5kLux |
| 曇り | EV12 | 10.2kLux |
| 雨曇り | EV11 | 5.12kLux |
| 陳列棚 | EV10 | 2.56kLux |
| 明るい部屋 | EV9 | 1.28kLux |
| エレベータ | EV8 | 640Lux |
| 体育館 | EV7 | 320Lux |
| 廊下 | EV6 | 160Lux |
| 休憩室 | EV5 | 80Lux |
| 暗い室内 | EV4 | 40Lux |
| 観客席 | EV3 | 20Lux |
| 映画館 | EV2 | 10Lux |
| 日没後 | EV1 | 5Lux |
| 薄明り | EV0 | 2.5Lux |
| 深夜屋内 | EV-1 | 1.25Lux |
| 月夜 | EV-2 | 0.63Lux |
| おぼろ月夜 | EV-3 | 0.31Lux |
| 星空 | EV-4 | 0.16Lux |

## ライセンス

MIT License

---

**ExpoCalc v1.0.5** - Camera Exposure Calculator

© 2026 NobuoJt
