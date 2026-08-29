# Backend-less Cloud Sync（バックエンドレス・クラウド同期）

The Boostersの同期スキームの完全なロジック記述です。**アプリはサーバを持たず、
ノートをローカルのプレーンファイルとして保存し、その保存フォルダをOSのクラウド
同期クライアントに任せる、という設計です。これは新規構想ではなく既に実装・
文書化済みの現行アーキテクチャで、`docs/ONEDRIVE-DESKTOP-SETUP.md` にOneDrive
向けの手順があり、設定画面（Storagesタブ）からリンクされています。

---

## 1. 全体像

```
  Device A                          Device B
 ┌────────────┐                    ┌────────────┐
 │ The Boosters│                    │ The Boosters│
 │ (Electron)  │                    │ (Electron)  │
 └─────┬──────┘                    └──────┬─────┘
       │ read/write local files            │
       ▼                                    ▼
 ┌──────────────────────────────────────────────┐
 │  クラウド同期フォルダ内の storage/            │
 │   ├─ boostnote.json     (folders[], version) │
 │   ├─ notes/<key>.cson   (1 note = 1 file)    │
 │   └─ attachments/<noteKey>/...  (画像等)      │
 └──────────────────────────────────────────────┘
       ▲                                    ▲
       └──── OneDrive / Dropbox / iCloud ───┘
              Google Drive などが実ファイルを双方向同期
```

アプリの責務は「ローカルフォルダを読み書きする」ことだけ。**ネットワーク通信・
認証・サーバは一切ありません**。同期の実体はOSのクラウドクライアントです。

> 補足: リポジトリ内で手順が明文化されているのは **OneDrive**（`docs/ONEDRIVE-DESKTOP-SETUP.md`）。
> Dropbox / iCloud Drive / Google Driveも **同一の仕組み**（任意のフォルダ同期
> クライアント）で同じように動きますが、個別手順の明文化はOneDriveのみです。

---

## 2. ディスク上のデータモデル

### 2.1ストレージ（フォルダ）

1つの「ストレージ」= ディスク上の1フォルダ。フォルダのメタデータは
`<storagePath>/boostnote.json` に入ります。

```jsonc
// <storagePath>/boostnote.json  (CSON で読み書き)
{
  "folders": [
    { "key": "…", "name": "Default", "color": "#E10051" }
  ],
  "version": "1.0"
}
```
- 参照実装: `resolveStorageData.js`（存在しなければ `{ folders: [], version: '1.0' }` を自動生成）
- 書き込みは `_.pick(storage, ['folders','version'])` なので、この2キーだけが保存される。

### 2.2ノート（1ノート = 1ファイル）

各ノートは `<storagePath>/notes/<key>.cson`。serialize/parseは **`@rokt33r/season`**（CSON）。

```coffee
# <storagePath>/notes/<uuid>.cson   （MARKDOWN_NOTE の例）
createdAt: '2026-07-16T00:00:00.000Z'
updatedAt: '2026-07-16T00:00:00.000Z'
type: 'MARKDOWN_NOTE'
folder: '<folderKey>'
title: 'First note'
tags: [ 'work', 'idea' ]
isStarred: false
isTrashed: false
content: '# First note\n\n本文…'
linesHighlighted: []
```

- `key` と `storage` はファイルに書かれない。読み込み時に **ファイル名**（`<key>.cson`）と
  **親ストレージ**から復元される（`resolveStorageNotes.js` が `data.key = basename(file,'.cson')`、
  `data.storage = storage.key` を注入）。生の `.cson` を開いてもkeyが無いのはこのため。
- SNIPPET_NOTE の場合は `content`/`linesHighlighted` の代わりに
  `description` と `snippets[]`（各 `{ name, mode, content, linesHighlighted }`）を持つ。
- キー生成: ノートは `keygen(true)` = **uuid v4**、ストレージは `keygen()` = 10バイトhex。

### 2.3添付ファイル

`<storagePath>/attachments/<noteKey>/<filename>`。本文中では **相対プレースホルダ**
`:storage/<noteKey>/<filename>` で参照し、描画時にのみ実 `file://…/attachments/…` に
書き換える（`attachmentManagement.js`、`fixLocalURLS`）。

> **重要**: 参照が相対プレースホルダなので、**フォルダごと移動・同期してもリンクは
> 壊れません**。逆に言うと、同期は `notes/`・`attachments/`・`boostnote.json` を
> **3点セットで**運ぶ必要があります。

---

## 3. 読み書きフロー

### 3.1起動時ロード（ディスク → メモリ、1回だけ）

```
Main.js: dataApi.init()  ──▶  INIT_ALL { storages, notes } を dispatch
   ├─ fetchStorages(): localStorage['storages'] を読む
   │     └─ fs.existsSync(path) が false のストレージは除外（!）
   ├─ resolveStorageData(): 各 boostnote.json から folders/version を読む
   └─ fetchNotes(): resolveStorageNotes() が notes/*.cson を全読み込み
```

- `dataApi.init()` の呼び出しは **起動時の1回のみ**（`Main.js`）。
- 以降、Reduxストアは **アプリ自身の書き込みの戻り値**でのみ更新される。
  セッション中にnotesディレクトリを再スキャンしない。

### 3.2書き込み（メモリ → ディスク）

- `createNote`: 衝突しないuuidを選び、`_.omit(noteData, ['key','storage'])` をCSONで書く。
- `updateNote`: 既存 `.cson` を読み、`Object.assign(…, input, { updatedAt: new Date() })` で上書き。
- `deleteNote`: `sander.unlinkSync` で削除 → `attachments/<noteKey>/` も削除。

いずれも書き込み後、戻り値のノートオブジェクトで `UPDATE_NOTE` 等をdispatchし、
UIに反映する。**ディスクを再読込しない**のがポイント。

---

## 4. 何が同期され、何が同期されないか

| データ | 場所 | 同期される？ |
|---|---|---|
| ノート本文＋メタ | `<storagePath>/notes/*.cson` | ✅（クラウドフォルダ内なら） |
| フォルダ定義・version | `<storagePath>/boostnote.json` | ✅ |
| 添付ファイル | `<storagePath>/attachments/**` | ✅ |
| ストレージ一覧（開く場所） | `localStorage['storages']` | ❌ マシンローカル |
| アプリ設定・テーマ・ホットキー・AIキー | `localStorage['config']` + `~/.boostnoterc` | ❌ マシンローカル |

**帰結**: 新デバイスでは、クラウド同期フォルダ内のstorageを **一度手動で「ストレージを
追加」**する必要がある（同期されるのはフォルダの中身であって「どのフォルダを開くか」
の設定ではない）。テーマ・ホットキー・AIキーも各デバイスで個別設定になる。

---

## 5. 競合と限界（設計上の割り切り）

このスキームには **アプリ内の競合解決が存在しません**。意図的な割り切りです。

- ライブ監視なし: notesディレクトリのファイル変更を監視するwatcherは無い
  （唯一の `fs.watchFile` はdevビルドバンドル用で、ノートとは無関係）。
  → **他デバイスがクラウド経由で書き込んでも、アプリ再起動まで反映されない**。
- 競合解決なし: `updatedAt` 比較やマージは行わない。2台でオフライン同時編集すると、
  **クラウドクライアント側がファイル単位の競合コピー**（例: `name-PC名.cson`）を作る。
  ユーザーが手動でどちらを残すか決める。
- Last-Write-Winsのサイレント損失の可能性（オンライン同時上書き時）。
- 設定は非同期（「何が同期され、何が同期されないか」の節）。

### 実務上の推奨運用
1. 1台での編集を終えてから、クラウド同期の完了を待って別デバイスを開く。
2. 別デバイスで編集する前に **アプリを再起動**して最新をロードする。
3. 競合コピーができたら手動で解消する（片方を残す）。
4. ストレージフォルダは常に存在させる（起動時 `fs.existsSync` で消えたパスは一覧から除外される）。

---

## 6. なぜこの設計か（トレードオフ）

| 得られるもの | 代償 |
|---|---|
| サーバ運用ゼロ・コストゼロ・認証情報ゼロ | リアルタイム同時編集は不可 |
| プレーンファイルなのでGit連携・grep・バックアップが容易 | 競合解決は手動 |
| プレーンテキストが自分の管理下から出ない（プライバシー） | セッション中の外部変更を自動反映しない |
| 実装が最小（クラウド同期はOSに委譲） | 新デバイス登録・設定は手動 |

将来リアルタイム多デバイス編集が必須要件になった場合は、Yjs CRDT +
self-hosted Hocuspocusへの移行が別トラックで検討されている（`docs/MODERNIZATION-2026-stack-selection.md`）。
現行のフォルダ同期はそのベースライン。

---

## 7. モダン化時の注意点（実装者向け）

- ESM/CJS × Vite: `deleteNote.js` / `moveNote.js` / `deleteFolder.js` は必ず
  `export default` を使う。`import` を含むファイルに `module.exports =` を書くと、
  Viteビルドで **黙って空モジュール**になる（jest/avaは緑のまま）。CommonJSに
  「整理」してはいけない。
- key/storageはファイルに無い（「ノート（1ノート = 1ファイル）」の節）。ファイル名と親ストレージから復元される。
- 起動時の存在チェック: 一時的に未マウント / クラウドで「容量解放」されたパスは
  起動時に一覧から落ちる。フォルダ自体は常に存在させる。

---

関連ページ: [[技術スタック|Tech-Stack]] ・ [[Home]]
リポジトリ内資料: `docs/ONEDRIVE-DESKTOP-SETUP.md`, `docs/MODERNIZATION-2026-stack-selection.md`
