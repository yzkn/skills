# /it-pro-writing-jp — マニュアル

## 1. 前提

Python 3.9 以降。追加のパッケージは使わない。チェックできる文字コードは UTF-8 だけである。

## 2. 収録物

| パス | 役割 |
| ---- | ---- |
| `skills/it-pro-writing-jp/SKILL.md` | スキル本体。優先順位、進め方、チェックの手順 |
| `skills/it-pro-writing-jp/references/notation.md` | スペース、記号、長音、漢字とひらがな |
| `skills/it-pro-writing-jp/references/style-rules.md` | 文法、敬語、仕様書、AI に多い癖 |
| `skills/it-pro-writing-jp/references/glossary.md` | IT 用語辞書 |
| `skills/it-pro-writing-jp/references/ux-writing-guidelines.md` | UI 文言と操作手順 |
| `skills/it-pro-writing-jp/references/extended-standards.md` | クラウド、API、アクセシビリティ、契約 |
| `skills/it-pro-writing-jp/references/cloud-vendors.md` | AWS と Google Cloud の日本語ドキュメントの表記 |
| `skills/it-pro-writing-jp/references/ai-patterns.md` | AI が書いた文章に多い癖 |
| `skills/it-pro-writing-jp/scripts/jp_lint.py` | 日本語のチェック（手動とフックで共用） |
| `skills/it-pro-writing-jp/scripts/jp_diff.py` | 推敲の前後で、意味に関わる語の増減を確認 |
| `skills/it-pro-writing-jp/scripts/extract_glossary.py` | 翻訳ファイルからの用語抽出 |
| `CLAUDE.md.snippet` | `~/.claude/CLAUDE.md` に追記する内容（任意） |
| `settings.json.snippet` | チェックフックの設定（任意） |

## 3. 導入と設定

導入のコマンドは [README.md](README.md) の「導入」にある。

次の 2 つは任意である。

- 普段の作業でもスキルを使わせる場合は、`CLAUDE.md.snippet` の内容を `~/.claude/CLAUDE.md` に追記する。
- ファイルの編集時に自動でチェックする場合は、`settings.json.snippet` の `PostToolUse` の項目を `~/.claude/settings.json` に追加する。既存のフックがある場合は、配列に要素を足す。`python` がない環境では `python3` に変える。

直さない語は、プロジェクトの `.it-pro-writing-jp/allow.txt` に 1 行に 1つずつ書く。

AWS か Google Cloud の表記でチェックする場合は、`--base aws` か `--base gcp` を付ける。プロジェクトの `.it-pro-writing-jp/base.txt` に `aws` か `gcp` と書くと、フックもその基準でチェックする。

環境変数 `JP_LINT_TEXTLINT=1` を設定すると、プロジェクトにある textlint もフックから実行する。プロジェクト内のプログラムが動くため、信頼できるリポジトリだけで使う。

## 4. 導入後の検証

`jp_lint.py` を日本語の Markdown に対して実行し、結果が表示されることを確認する。終了コードは、`ERROR` があれば 1、読み取れないファイルがあれば 2 である。

## 5. 既知の制約

- `WARN` と `jp_diff.py` の出力は確認する候補で、誤りとは限らない。
- 語の増減に表れない意味の変化は検出できない。

## 6. 正本からの更新

正本は [yzkn/Claude-it-pro-writing-jp](https://github.com/yzkn/Claude-it-pro-writing-jp) で、このパッケージはコミット `e9b6b88f4b38a01080e487e62fcf37f529ec89b4` の `it-pro-writing-jp/` をそのままコピーしたものである。修正は正本に加え、`skills/it-pro-writing-jp/` を丸ごと置き換えて取り込む。そのとき、README.md と、この節のコミットも更新する。
