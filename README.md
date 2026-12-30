# davaq

ロケール識別子の plural audit が本番で気づかれないまま失敗するのではなく、CI ではっきり失敗してほしいときは、davaq を使ってください。

ロケール識別子向けの plural audit チェック(Python、単一ファイル、依存パッケージなし)


## リンク

- [リリース](https://github.com/fehoz/komik/releases)と[Wiki](https://github.com/fehoz/komik/wiki)

## 問題の背景

このプロジェクトはエッジケースが軸です。例 1: 並べ替えの順序はロケールで決まり、コードポイントの順序では決まりません。例 2: 翻訳が欠けているときにユーザーに何が表示されるかは、フォールバックの連鎖で決まります。

## セットアップ

```sh
pip install git+https://github.com/fehoz/komik
```

依存パッケージはなく、Python 3.10 以降が必要です。

## クイックスタート

```sh
python -m davaq sample.locale
```

コードから呼び出す場合:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

何も見つからなければ 0、チェックが失敗すれば 1、入力を読めなければ 2 を返します。

## コマンドラインオプション

| オプション | 効果 |
|---|---|
| `--apply` | 修正を新しいファイルに書き出す |
| `--stop` | 最初に失敗したチェックで停止する |
| `--json` | 指摘を JSON 配列で出力する |

## チェック項目

- 中国語では、地域よりも zh-Hant のようなスクリプトのサブタグのほうが重要です。
- 数値の書式では、ロケールによってカンマとピリオドの役割が入れ替わります。
- BCP 47 のタグはハイフンを使い、POSIX のロケールはアンダースコアを使います。

## よくある質問

**大きな入力は扱えますか?**
ロケールを少しずつ読み込むので、メモリ使用量は低いままです。

**なぜ本格的なフレームワークにしないのですか?**
依存関係のツリーを増やさず、スクリプトにそのまま組み込めるように作られているからです。

**同じ入力なら同じ出力になりますか?**
はい、バイト単位で完全に一致します。

**CI で使えますか?**
はい。終了ステータスに加えて、必要に応じて JSON も使えます。


## 非対応の事項

地域ごとの表記の違いは認識しますが、正規化はしません。

## 問題の報告

ほとんどのバグはエッジケースなので、問題の入力をそのまま貼り付けてください。

## リファレンス

並べ替えの順序はロケールで決まり、コードポイントの順序では決まりません。翻訳が欠けているときにユーザーに何が表示されるかは、フォールバックの連鎖で決まります。中国語では、地域よりも zh-Hant のようなスクリプトのサブタグのほうが重要です。数値の書式では、ロケールによってカンマとピリオドの役割が入れ替わります。BCP 47 のタグはハイフンを使い、POSIX のロケールはアンダースコアを使います。複数形の規則は言語ごとに異なり、複数形が 6 つある言語もあります。

## 実行例

```
[OK] davaq locale=1 sorting order depends on locale, not on code point order
[OK] davaq locale=2 fallback chains decide what a user sees when a translation i
[WARN] davaq locale=3 script subtags like zh-Hant matter more than region for Chin
[OK] davaq locale=4 number formatting swaps comma and period between locales
[FIXABLE] davaq locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
```

## テストの方法

各チェックを小さな入力で実行し、結果をゴールデンファイルと比較します。リグレッションが出たら、新しいゴールデンファイルを追加します。

## 設計原則

結果の順序は安定しています。曖昧な入力は、解釈せずに指摘します。既定では厳格に失敗し、オプションで緩めます。

## リリース

- 0.1.0 を GitHub のリリースとして公開しました。

## 対象範囲

davaq が扱うのは、ロケール識別子の plural audit だけです。形式の変換などそれ以外は他のツールに任せ、出力を小さく保ちます。
