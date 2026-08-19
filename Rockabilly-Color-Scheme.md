# Rockabilly

真空管アンプの朱赤と琥珀を、ニュートラルなチャコールに載せた暗色スキーム。
The Boosters の UI テーマとして生まれたものを、エディタ・ターミナルでも使える形に切り出しています。

配色の原盤は `assets/rockabilly/palette.json` ただ 1 つで、各形式はそこから生成します。手で書き写した値はありません。

## 使う

The Boosters では環境設定の **インターフェース** から選べます。

- インターフェーステーマ: `Rockabilly`
- エディタのテーマ: `Rockabilly`

他のツールでは `assets/rockabilly/dist/` の各ファイルを使います。

| ツール | ファイル |
| --- | --- |
| CodeMirror 5 | `dist/codemirror/rockabilly.css` |
| VS Code | `dist/vscode/`（拡張機能の雛形一式） |
| iTerm2 | `dist/iterm2/Rockabilly.itermcolors` |
| Windows Terminal | `dist/windows-terminal/rockabilly.json` |
| Alacritty | `dist/alacritty/rockabilly.toml` |
| kitty | `dist/kitty/rockabilly.conf` |
| WezTerm | `dist/wezterm/rockabilly.lua` |
| base16 / tinted-theming | `dist/base16/base16-rockabilly.yaml` |
| CSS カスタムプロパティ | `dist/css/rockabilly.css` |

## 色

### UI

アプリの UI テーマ（`browser/styles/index.styl` の `$ui-rockabilly-*`）と同じ値です。ここを変えるとエディタと UI が食い違います。

| 名前 | 値 | 出どころ |
| --- | --- | --- |
| `bg` | `#1C1C1E` | backgroundColor |
| `bgAlt` | `#242426` | noteList-backgroundColor |
| `surface` | `#2A2A2D` | button-backgroundColor |
| `border` | `#333336` | borderColor |
| `fg` | `#EAEAEA` | text-color |
| `muted` | `#9A9A9E` | inactive-text-color |
| `accent` | `#D7263D` | active-color |
| `accentAlt` | `#E8A33D` | button--hover-color |

### 構文

地 `#1C1C1E` に対する実測コントラスト付き。本文として読む色はすべて WCAG 2.1 の 1.4.3（4.5:1）を満たします。

| 名前 | 値 | 役割 | コントラスト |
| --- | --- | --- | --- |
| `red` | `#F0576B` | キーワード・削除・エラー | 5.09:1 |
| `orange` | `#E8A33D` | 定数・数値・属性 | 7.89:1 |
| `yellow` | `#E8C86A` | クラス・型・見出し | 10.45:1 |
| `green` | `#93C572` | 文字列・追加 | 8.48:1 |
| `teal` | `#63C5B5` | 組み込み・エスケープ | 8.25:1 |
| `blue` | `#7BB0DE` | 関数・定義 | 7.38:1 |
| `purple` | `#C39BE0` | 演算子・タグ・リンク | 7.36:1 |
| `comment` | `#8A8A90` | コメント | 4.96:1 |
| `brown` | `#C0865B` | 非推奨・埋め込みタグ (base0F) | 5.51:1 |

朱赤 `#D7263D` は地に対して 3.43:1 です。**文字には使わず**、カーソル・枠・バッジなど非テキスト（1.4.11 の 3:1）に限っています。構文色の赤は明度を上げた `#F0576B`（5.09:1）を使います。

### ANSI 16 色

ターミナル向け。`black` は地そのもの、`brightBlack` は「暗いこと自体が役割」なので下限を 3:1 に置いています。

| 名前 | 値 |
| --- | --- |
| `black` | `#1C1C1E` |
| `red` | `#EA4A5E` |
| `green` | `#7FB05C` |
| `yellow` | `#E8A33D` |
| `blue` | `#5B95C9` |
| `magenta` | `#A87BCB` |
| `cyan` | `#49AE9E` |
| `white` | `#C8C8CC` |
| `brightBlack` | `#7E7E84` |
| `brightRed` | `#F0576B` |
| `brightGreen` | `#93C572` |
| `brightYellow` | `#E8C86A` |
| `brightBlue` | `#7BB0DE` |
| `brightMagenta` | `#C39BE0` |
| `brightCyan` | `#63C5B5` |
| `brightWhite` | `#F2F2F4` |

## 触る

色を変えたら必ずこの順で通します。

```
node assets/rockabilly/check-contrast.mjs   # 下限割れがあれば exit 1
node assets/rockabilly/build.mjs            # 全形式を生成し直す
npx jest tests/lib/rockabillyPalette.test.js
```

テストは、原盤と生成物がずれていないこと・アプリの UI テーマと地と朱赤が同じであること・コントラストの下限を満たすことを見ています。**生成し直さずに原盤だけ変えると落ちます。**

## 外部配信

段取りは `assets/rockabilly/DISTRIBUTION.md`、進行は [#138](https://github.com/BoxPistols/TheBoosters/issues/138) で追っています。

本体は GPL-3.0 ですが、配色は他ツールへ持ち出せるよう **MIT** で出す想定です。
