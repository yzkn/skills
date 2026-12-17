# /pii-mask — マニュアル

## 1. 前提

Python。正本では、Windows の Python 3.13 で動作を確認している。依存パッケージは `requirements.txt` でバージョンを固定している。

## 2. 収録物

| パス | 役割 |
| ---- | ---- |
| `skills/pii-mask/SKILL.md` | スキル本体。原文を読まないための規則と手順 |
| `skills/pii-mask/config/rules.yaml` | 検出ルール、タグ名、ホワイトリスト |
| `skills/pii-mask/masker/__init__.py` | パッケージの初期化 |
| `skills/pii-mask/masker/pipeline.py` | 検出と仮名化の全体の流れ |
| `skills/pii-mask/masker/sudachi_recognizer.py` | SudachiPy による固有名詞と会社名の検出 |
| `skills/pii-mask/masker/pseudonymizer.py` | 重複の解消と連番のタグ付け |
| `skills/pii-mask/masker/restore.py` | 対応表を使った復元 |
| `skills/pii-mask/masker/textutil.py` | 全角と半角の正規化、分割、CSV の解析 |
| `skills/pii-mask/masker/fileio.py` | 文字コードと改行コードを保つ入出力 |
| `skills/pii-mask/masker/errors.py` | 例外の定義 |
| `skills/pii-mask/requirements.txt` | 依存パッケージ |
| `skills/pii-mask/run_masker.py` | マスク用の CLI |
| `skills/pii-mask/run_restore.py` | 復元用の CLI |

## 3. 導入と設定

導入のコマンドは [README.md](README.md) の「導入」にある。

検出のルールは `config/rules.yaml` で変更する。

| 目的 | 項目 |
| ---- | ---- |
| 特定の語を必ずマスクする | `custom_terms` |
| 社内 ID の形式を追加する | `regex_patterns` |
| CSV の見出しを追加する | `csv_columns` |
| 一般語をマスクの対象から外す | `whitelist` |

実際の顧客名などを `custom_terms` に書いた `rules.yaml` は、公開リポジトリに登録しない。

## 4. 導入後の検証

架空の氏名を書いたテキストファイルを `run_masker.py` でマスクし、`run_restore.py` で元に戻ることを確認する。終了コードは、0 が成功、1 が一部または全部の失敗、2 が指定の誤りである。

## 5. 既知の制約

- 対応する形式は `.txt`、`.csv`、`.tsv`、`.md`、`.log` である。Word・Excel・PDF は直接処理できない。
- 辞書にない人名、会社名、地名や、文章で書かれた機微情報は漏れる場合がある。反対に、番号の並びや一般語を誤ってマスクする場合もある。検出の制限の一覧は、正本の README にある。

## 6. 正本からの更新

正本は [yzkn/Claude-pii-mask](https://github.com/yzkn/Claude-pii-mask) で、このパッケージはコミット `c4d393fc6e36a43059f4dcbf43cc16f518f44b55` の `pii-mask/` をそのままコピーしたものである。修正は正本に加え、`skills/pii-mask/` を丸ごと置き換えて取り込む。そのとき、README.md と、この節のコミットも更新する。
