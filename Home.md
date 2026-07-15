# The Boosters Wiki

**The Boosters** は、ディスコン化した Boostnote（BoostIO, GPL-3.0）を fork し、
ビルド系・Electron をモダン化した **ローカルファースト / バックエンドレス** の
Markdown ノートアプリです。

## 設計の核: バックエンドレス同期

サーバを持ちません。ノートは **1 ノート = 1 個のプレーンファイル（`.cson`）**
としてローカルのストレージフォルダに保存され、そのフォルダを
**ユーザー自身のクラウド同期フォルダ**（Dropbox / iCloud Drive / Google Drive /
OneDrive）に置くことで、複数デバイス間の同期を実現します。同期の主体はアプリ
ではなく、OS のクラウド同期クライアントです。

```
[Device A] The Boosters ─┐
                         ├─ 同じクラウド同期フォルダ内の storage/ を読み書き
[Device B] The Boosters ─┘        （notes/*.cson, boostnote.json, attachments/）
                    ▲
          Dropbox / iCloud / Google Drive / OneDrive が実ファイルを同期
```

## ページ一覧

- **[[技術スタック|Tech-Stack]]** — Electron / React / Redux / Vite / CSON など、レイヤ別スタックと永続化の住所
- **[[Backend-less Cloud Sync|Backend-less-Cloud-Sync]]** — バックエンドレス同期スキームのロジック（保存形式・読み書きフロー・競合と限界・運用手順）

## ライセンス

**GPL-3.0**（BoostIO / Boostnote から継承）。
