# /it-pro-writing-jp

日本語の IT 技術文書（README、手順書、設計書、仕様書、API リファレンス、障害報告、UI 文言など）を作成、推敲、査読する。AWS や Google Cloud についての文書では、各社の日本語ドキュメントの表記に合わせる。「日本語を推敲して」「技術文書をレビューして」「表記を統一して」で自動適用。

|            |                                                                 |
| ---------- | --------------------------------------------------------------- |
| 種別       | Claude Code スキル（スクリプト同梱）                            |
| 導入先     | `~/.claude/skills/it-pro-writing-jp/` または `.claude/skills/it-pro-writing-jp/` |
| 公開区分   | 🟢 公開可（独自）                                                |
| 正本       | [yzkn/Claude-it-pro-writing-jp](https://github.com/yzkn/Claude-it-pro-writing-jp)（コミット e9b6b88 時点のコピー） |

## これは何か

[Microsoft の日本語スタイルガイド](https://aka.ms/japanese-styleguide)を基準に、用語、表記、文の組み立てを整える。カタカナ複合語だけは Microsoft の規則と異なり、`アクセストークン` のようにスペースを入れずに書く。AWS か Google Cloud を基準にする文書では、各社の日本語ドキュメントの表記に切り替えられる。

スキル本体の規則に加えて、表記をチェックするスクリプト（`jp_lint.py`）と、推敲の前後で意味に関わる語の増減を調べるスクリプト（`jp_diff.py`）を同梱する。`jp_lint.py` は、ファイルの編集時に動くフックとしても使える。

このスキルは個人が作成したもので、Microsoft などの組織が認定したものではない。

## 正本との関係

正本のスキル本体と 2 つの設定例をコピーした。正本にあるテスト（`tests/`）は同梱していない。

## 導入

```sh
mkdir -p ~/.claude/skills
cp -r packages/claude-skill-it-pro-writing-jp/skills/it-pro-writing-jp ~/.claude/skills/
```

**スキルは必ずディレクトリ形式（`it-pro-writing-jp/SKILL.md`）で置く。** フラットな `.md` として置くと、スキルとして登録されない。

## 使い方

`/it-pro-writing-jp` で明示的に呼び出す。frontmatter の `description` に一致する依頼で自動適用もされる。チェックだけを実行することもできる。

```sh
python ~/.claude/skills/it-pro-writing-jp/scripts/jp_lint.py README.md
python ~/.claude/skills/it-pro-writing-jp/scripts/jp_lint.py --spec 要件定義書.md
python ~/.claude/skills/it-pro-writing-jp/scripts/jp_lint.py --base aws 手順書.md
```

## 収録ファイル

- `skills/it-pro-writing-jp/SKILL.md`（11.3 KB）
- `skills/it-pro-writing-jp/references/notation.md`（7.0 KB）
- `skills/it-pro-writing-jp/references/style-rules.md`（10.1 KB）
- `skills/it-pro-writing-jp/references/glossary.md`（15.2 KB）
- `skills/it-pro-writing-jp/references/ux-writing-guidelines.md`（5.3 KB）
- `skills/it-pro-writing-jp/references/extended-standards.md`（3.9 KB）
- `skills/it-pro-writing-jp/references/cloud-vendors.md`（6.9 KB）
- `skills/it-pro-writing-jp/references/ai-patterns.md`（7.4 KB）
- `skills/it-pro-writing-jp/scripts/jp_lint.py`（24.8 KB）
- `skills/it-pro-writing-jp/scripts/jp_diff.py`（8.1 KB）
- `skills/it-pro-writing-jp/scripts/extract_glossary.py`（2.9 KB）
- `CLAUDE.md.snippet`（0.6 KB）
- `settings.json.snippet`（0.3 KB）

## 単体利用時の注意

他のパッケージのファイルは参照しない（単体で動く）。`settings.json.snippet` は、スキルを `~/.claude/skills/` に置いた場合のパスで書いてある。プロジェクトの `.claude/skills/` に置いた場合は、パスを書き換える。

## ライセンス

Apache License 2.0。同梱の `LICENSE` を参照。

著作権表示: **Copyright 2026 YA**（記入済み）

## 詳細

前提・検証・既知の制約は [MANUAL.md](MANUAL.md) にある。
