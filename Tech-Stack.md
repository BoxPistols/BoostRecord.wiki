# 技術スタック (Tech Stack)

The BoostersはBoostnote Legacy（BoostIO, GPL-3.0）をforkし、ビルド系と
ランタイムを段階的にモダン化した **ローカルファースト / バックエンドレス** の
ノートアプリです。「サーバを持たず、ノートを1ファイル = 1ノートのプレーンな
ファイル（`.cson`）として保存し、その保存フォルダをユーザー自身のクラウド同期
フォルダ（Dropbox / iCloud Drive / Google Drive / OneDrive）に置くことで
複数デバイス同期を実現する」というスキームが設計の前提です。詳細は
[[Backend-less Cloud Sync|Backend-less-Cloud-Sync]] を参照。

> 版数は **現行インストール版（pnpm-lock.yaml準拠）** を実測して記載。依存更新で
> パッチは前後します。

## レイヤ別スタック

| レイヤ | 採用技術 | バージョン | 備考 |
|---|---|---|---|
| デスクトップシェル | **Electron** | 28.3.3 | Chromium 120 / Node 18系。旧legacyはElectron 4 |
| UIフレームワーク | **React** + react-dom | 16.14.0 | Hooks対応。class componentと併存 |
| 状態管理 | **Redux** + react-redux | redux 3.7.2 / react-redux 7.2.9 | action/reducerは `browser/main/store.js` |
| ルーティング | connected-react-router | 6.9.3 | Redux連携ルーター |
| エディタコア | **CodeMirror 5** | 5.65.21 | Markdownソース編集 |
| Markdownレンダラ | markdown-it | 6.1.1 | previewパイプライン |
| スタイル | **CSS Modules (Stylus)** | — | `.styl` ファイル |
| ビルド（本番/開発） | **Vite** | 6.4.3 | `vite build`（`--watch` でdev）。webpack 1から移行 |
| 旧ビルド（撤去進行中） | webpack / grunt | webpack 1.15.0 / grunt 0.4.5 | 段階的に廃止 |
| テスト | **Jest**（コンポーネント）+ **AVA**（データ層） | jest 22.4.4 / ava 0.25.0 | `npm test` |
| Lint / Format | ESLint + Prettier | eslint 4.19.1 | pre-commitでlint |
| パッケージング | electron-builder | — | mac universal / win x64、ad-hoc署名 |

## ストレージ / 永続化に関わる依存

| パッケージ | バージョン | 役割 |
|---|---|---|
| **@rokt33r/season** | 5.3.1 | CSON（CoffeeScript Object Notation）の読み書き。各ノート `.cson` と `boostnote.json` のserialize/parse |
| **sander** | 0.5.1 | PromiseベースのファイルI/O（ノートの読み書き・存在確認・削除） |
| **fs-extra** | 11.x | 追加のファイル操作 |
| **electron-config** | 1.0.0 | 一部のマシンローカル設定（例: autoUpdateEnabled）の永続化 |
| **moment** | 2.30.1 | createdAt / updatedAtの日時整形 |
| **lodash** | 4.x | データ整形ユーティリティ全般 |
| **uuid** / keygen | 3.4.0 | ノートキー生成（`keygen(true)`=uuid v4、ストレージキー=10 byte hex） |

## 永続化の住所（どこに何が保存されるか）

| データ | 保存先 | 形式 | 同期対象か |
|---|---|---|---|
| ノート本文＋メタデータ | `<storagePath>/notes/<key>.cson` | CSON（1ノート1ファイル / season経由） | ✅ 同期する（クラウドフォルダに置く核） |
| フォルダ定義・ストレージメタ | `<storagePath>/boostnote.json` | JSON互換（season/CSONで読み書き / `folders[]`, `version`） | ✅ 同期する |
| 添付画像 | `<storagePath>/attachments/<noteKey>/…` | バイナリ | ✅ 同期する（本文の `:storage` 参照先） |
| ストレージ一覧（開く場所） | `localStorage['storages']` | JSON（`key/type/name/path/isOpen`） | ❌ マシンローカル（各デバイスで登録） |
| アプリ設定 | `localStorage['config']` + `~/.boostnoterc` | JSON / RC | ❌ 基本マシンローカル |

> ポイント: **同期されるのはストレージ「フォルダの中身」だけ**。「どのフォルダを
> ストレージとして開くか」は各デバイスの `localStorage` にあるため、新デバイスでは
> クラウド同期フォルダ内の場所を一度手動で「ストレージを追加」する必要があります。

## モダン化の方針（サマリ）

- Legacyを製品としてそのまま延命しつつ、ビルド（webpack 1 → Vite）と
  Electron（4 → 28）を更新。React/Reduxの大改修は避ける（互換維持）。
- 将来のリアルタイム協調（Yjs CRDT / self-hosted Hocuspocus）は別トラックで検討中。
  現行の「バックエンドレス＝クラウドフォルダ同期」はその前段のベースライン。

関連ページ: [[Backend-less Cloud Sync|Backend-less-Cloud-Sync]] ・ [[Home]]
