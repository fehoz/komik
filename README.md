# sozul

sozul は、ファイルパスを unc map の観点で検証し、問題を安定した並べ替え可能な形式で報告します。

ファイルパス向けの unc map チェック(Python、単一ファイル、依存パッケージなし)


## リンク

- [リリース](https://github.com/fehoz/komik/releases)と[Wiki](https://github.com/fehoz/komik/wiki)

## 問題の背景

大文字小文字を区別しないファイルシステムでは、Readme.md と README.md が衝突します。それだけでもチェックの理由になります。さらに、パス長の上限は、システムや API ごとに異なります。

## クイックスタート

```sh
python -m sozul sample.path
```

コードから呼び出す場合:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

何も見つからなければ 0、チェックが失敗すれば 1、入力を読めなければ 2 を返します。

## チェック項目

- シンボリックリンクによって、別々の 2 つのパスが同じファイルを指すことがあります。
- Windows はどちらのスラッシュも受け付けますが、片方だけの API もあります。
- Unicode のファイル名は、OS によって NFC か NFD のどちらかで保存されます。

## セットアップ

```sh
pip install git+https://github.com/fehoz/komik
```

依存パッケージはなく、Python 3.10 以降が必要です。

## コマンドラインオプション

| オプション | 効果 |
|---|---|
| `--no-output` | 終了ステータスだけを使う |
| `--json` | 指摘を JSON 配列で出力する |
| `--apply` | 修正を新しいファイルに書き出す |
| `--stop` | 最初に失敗したチェックで停止する |
| `--first N` | 最初の N 件のパスだけをチェックする |

## 非対応の事項

極端な入力では遅くなることがありますが、正しさを優先します。

## 問題の報告

プルリクエストには、修正前は失敗するテストを含めてください。

## リファレンス

大文字小文字を区別しないファイルシステムでは、Readme.md と README.md が衝突します。パス長の上限は、システムや API ごとに異なります。シンボリックリンクによって、別々の 2 つのパスが同じファイルを指すことがあります。Windows はどちらのスラッシュも受け付けますが、片方だけの API もあります。Unicode のファイル名は、OS によって NFC か NFD のどちらかで保存されます。CON や NUL のような予約名は、Windows ではファイルにできません。

## 実行例

```
[OK] sozul path=1 case-insensitive file systems make Readme.md and README.md c
[OK] sozul path=2 path length limits differ between systems and APIs
[OK] sozul path=3 symlinks can make two different paths point to one file
[WARN] sozul path=4 Windows accepts both slashes but some APIs only one
[FIXABLE] sozul path=5 Unicode file names may be stored in NFC or NFD depending on 
[WARN] sozul path=6 reserved names like CON and NUL cannot be files on Windows
[WARN] sozul path=7 case-insensitive file systems make Readme.md and README.md c
[WARN] sozul path=8 path length limits differ between systems and APIs
```

## テストの方法

各チェックを小さな入力で実行し、結果をゴールデンファイルと比較します。リグレッションが出たら、新しいゴールデンファイルを追加します。

## 設計原則

結果の順序は安定しています。結果は stdout に、エラーは stderr に出力します。すべての設定はコマンドラインオプションで行います。

## リリース

- 0.1.0 を GitHub のリリースとして公開しました。

## 対象範囲

sozul が扱うのは、ファイルパスの unc map だけです。形式の変換などそれ以外は他のツールに任せ、出力を小さく保ちます。

## 開発状況

まだ若いプロジェクトですが、日々使われています。各リリースのノートはリリースページに載せ、変更履歴ファイルにも同じ内容を記載しています。
