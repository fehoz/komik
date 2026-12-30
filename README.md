# hibog

INI・設定ファイルの continuation map が本番で気づかれないまま失敗するのではなく、CI ではっきり失敗してほしいときは、hibog を使ってください。

INI・設定ファイル向けの continuation map チェック(Python、単一ファイル、依存パッケージなし)


## リンク

- [リリース](https://github.com/fehoz/komik/releases)と[Wiki](https://github.com/fehoz/komik/wiki)

## 問題の背景

実際によく起きる問題があります。重複したキーは、ライブラリによって上書き、追記、エラーのいずれかになります。これとは別に、値の後ろのコメントを、値の一部として扱うパーサーがあります。

## セットアップ

```sh
pip install git+https://github.com/fehoz/komik
```

依存パッケージはなく、Python 3.10 以降が必要です。

## クイックスタート

```sh
python -m hibog sample.ini
```

コードから呼び出す場合:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

何も見つからなければ 0、チェックが失敗すれば 1、入力を読めなければ 2 を返します。

## コマンドラインオプション

| オプション | 効果 |
|---|---|
| `--first N` | 最初の N 件の設定だけをチェックする |
| `--apply` | 修正を新しいファイルに書き出す |
| `--json` | 指摘を JSON 配列で出力する |

## チェック項目

- セクション名は、大文字と小文字を区別することもあれば、しないこともあります。
- セクション外のキーは、受け付けるパーサーもあれば拒否するパーサーもあります。
- 先頭に空白を置く行継続は、Python の configparser の機能です。
- INI には標準がなく、パーサーごとに独自のコメントやエスケープの規則を採用しています。

## よくある質問

**同じ入力なら同じ出力になりますか?**
はい、バイト単位で完全に一致します。

**INI・設定ファイルを書き換えますか?**
いいえ、決して触れません。修正を指定した場合も、結果は新しいファイルに書き出されます。


## 非対応の事項

壊れた設定は自動では修復せず、一覧にして報告します。

## 問題の報告

問題が分かる最小の設定を添えて、Issue を作成してください。

## リファレンス

重複したキーは、ライブラリによって上書き、追記、エラーのいずれかになります。値の後ろのコメントを、値の一部として扱うパーサーがあります。セクション名は、大文字と小文字を区別することもあれば、しないこともあります。セクション外のキーは、受け付けるパーサーもあれば拒否するパーサーもあります。先頭に空白を置く行継続は、Python の configparser の機能です。INI には標準がなく、パーサーごとに独自のコメントやエスケープの規則を採用しています。

## 実行例

```
[FIXABLE] hibog setting=1 repeated keys either override, append or raise, depending on
[WARN] hibog setting=2 inline comments after a value are part of the value for some
[WARN] hibog setting=3 section names may or may not be case-sensitive
[OK] hibog setting=4 keys outside any section are accepted by some parsers and re
[WARN] hibog setting=5 line continuation with leading whitespace is a Python config
[WARN] hibog setting=6 there is no INI standard; every parser picks its own comment
[WARN] hibog setting=7 repeated keys either override, append or raise, depending on
```

## テストの方法

各チェックを小さな入力で実行し、結果をゴールデンファイルと比較します。リグレッションが出たら、新しいゴールデンファイルを追加します。

## 設計原則

結果の順序は安定しています。すべての設定はコマンドラインオプションで行います。曖昧な入力は、解釈せずに指摘します。

## リリース

- 0.1.0 を GitHub のリリースとして公開しました。
