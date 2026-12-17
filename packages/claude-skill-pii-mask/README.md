# /pii-mask

テキスト・CSV・TSV・Markdown・ログに含まれる個人情報と機微情報を、LLM に渡さずローカルのスクリプトで仮名化（`[人名_1]` など）し、対応表から復元する。「個人情報をマスクして」「匿名化して」「マスクを元に戻して」で自動適用。

|            |                                                                 |
| ---------- | --------------------------------------------------------------- |
| 種別       | Claude Code スキル（スクリプト同梱）                            |
| 導入先     | `~/.claude/skills/pii-mask/` または `.claude/skills/pii-mask/` |
| 公開区分   | 🟢 公開可（独自）                                                |
| 正本       | [yzkn/Claude-pii-mask](https://github.com/yzkn/Claude-pii-mask)（コミット c4d393f 時点のコピー） |

## これは何か

人名、会社名、住所、電話番号、メールアドレス、社内 ID などを検出し、種類と連番のタグに置き換える。検出には Microsoft Presidio、GiNZA、SudachiPy、正規表現を使い、生成 AI（LLM）は呼び出さない。Claude が原文と対応表を読まないようにする手順を `SKILL.md` に定めている。

> [!WARNING]
> 自動検出には漏れがある。マスク済みファイルを共有する前に、目視で確認する。

## 正本との関係

正本のスキル本体をコピーした。正本にあるテスト（`tests/`）と、動作確認用のサンプル（`sample_input/`）は同梱していない。

## 導入

```sh
mkdir -p ~/.claude/skills
cp -r packages/claude-skill-pii-mask/skills/pii-mask ~/.claude/skills/
cd ~/.claude/skills/pii-mask
python -m venv .venv
.venv/bin/python -m pip install -r requirements.txt  # Windows の場合: .venv/Scripts/python
```

依存パッケージのインストール時に、GiNZA のモデルと Sudachi の辞書もダウンロードされる。インストール後の処理は、オフラインで動作する。

**スキルは必ずディレクトリ形式（`pii-mask/SKILL.md`）で置く。** フラットな `.md` として置くと、スキルとして登録されない。

## 使い方

`/pii-mask` で明示的に呼び出す。frontmatter の `description` に一致する依頼で自動適用もされる。CLI として直接実行することもできる（Windows の場合は `.venv/Scripts/python` を使う）。

```sh
cd ~/.claude/skills/pii-mask
.venv/bin/python run_masker.py -i <入力> -o <出力先フォルダー> --save-mapping
.venv/bin/python run_restore.py -i <出力先フォルダー> -m <出力先フォルダー>.mapping.json -o <復元先フォルダー>
```

> [!CAUTION]
> 対応表（`*.mapping.json`）には原文の個人情報が含まれる。マスク済みファイルと一緒に共有しない。

## 収録ファイル

- `skills/pii-mask/SKILL.md`（4.0 KB）
- `skills/pii-mask/config/rules.yaml`（9.9 KB）
- `skills/pii-mask/masker/__init__.py`（0.4 KB）
- `skills/pii-mask/masker/pipeline.py`（12.0 KB）
- `skills/pii-mask/masker/sudachi_recognizer.py`（8.1 KB）
- `skills/pii-mask/masker/pseudonymizer.py`（7.4 KB）
- `skills/pii-mask/masker/restore.py`（0.7 KB）
- `skills/pii-mask/masker/textutil.py`（2.9 KB）
- `skills/pii-mask/masker/fileio.py`（1.9 KB）
- `skills/pii-mask/masker/errors.py`（0.2 KB）
- `skills/pii-mask/requirements.txt`（0.2 KB）
- `skills/pii-mask/run_masker.py`（7.9 KB）
- `skills/pii-mask/run_restore.py`（5.0 KB）

## 単体利用時の注意

他のパッケージのファイルは参照しない。依存パッケージは同梱していないので、導入時にインストールする。

## ライセンス

Apache License 2.0。同梱の `LICENSE` を参照。依存パッケージは同梱しておらず、それぞれのライセンスに従う。

著作権表示: **Copyright 2026 YA**（記入済み）

## 詳細

前提・検証・既知の制約は [MANUAL.md](MANUAL.md) にある。
